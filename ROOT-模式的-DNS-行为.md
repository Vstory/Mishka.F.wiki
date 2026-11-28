# ROOT 模式的 DNS 行为

ROOT 模式**恒为 redir-host**，与订阅里写什么无关。这不是 bug，是 `bca4a6a` 的设计决定；想在 ROOT 下让 Google Play 这类域名正常分流，正确做法是用 JS 覆写前插域名规则，而不是改 DNS 模式。

## 为什么强制 redir-host

`app/src/main/native/mishka_core/root_dns.go` 的 `rootDNSOption` 无条件覆盖订阅值：

```go
func rootDNSOption(cfg *config.Config) {
	cfg.DNS.Listen = ""
	cfg.DNS.EnhancedMode = C.DNSMapping   // 无论订阅写 fake-ip 还是 redir-host
}
```

执行时机决定了它盖得住一切：`runtime.go` 里这行 option 是在配置读完、所有覆写与 UI 覆写（`ConfigurationOverride.dns.enhancedMode`）生效**之后**才 append 的，所以订阅和设置页都压不过它。VPN 模式（`vpnMode`）走另一条分支，不碰 `enhanced-mode`——**fake-ip 只存在于 VPN 模式**。

设计理由写在提交信息里：

> Forcing redir-host on ROOT to prevent shared fake-IP cache poisoning.

提交：<https://github.com/Vstory/Mishka.F/commit/bca4a6a716e237327809940fc1d54e95b314d538>

配套测试把结论钉死了（`root_dns_test.go` 的 `TestRootDNSMappingRetainsCachedFakeIPLookup`）：

```go
cached := cfg.DNS.FakeIPPool.Lookup("www.google.com")
rootDNSOption(cfg)
if mapper.FakeIPEnabled() {
	t.Fatal("ROOT DNS would issue new fake addresses to bypass applications")
}
// 但旧缓存必须仍能反查出 host，VPN → ROOT 切换时不断已有连接
host, ok := mapper.FindHostByIP(cached)
```

要点：**ROOT 不再发新的 fake 地址，但保留旧缓存的反查能力**。

## 三条技术原因

**① 共享的 DNS 面 + 单例 fake-ip 池**

ROOT 的原生 listener 只绑 loopback 的独立端口，本机 DNS 在 nat OUTPUT 被 DNAT 过来，53 端口留给 Android tethering 的 dnsmasq（见 `RootDnsApplier.kt` 头部注释）。这条链路的消费者不止一个 App，还包括 tethering 下挂的设备，而 fake-ip 池是进程内全局单例——多个来源共用一个池，A 拿到的 `198.18.x.y` 会被 B 的连接命中，反查出别人的域名。

**② fake-ip 是死地址，靠「100% 拦截」活着**

fake-ip 能否用，完全取决于这条连接一定被 mihomo 接住并 `FindHostByIP` 反查（`tunnel.go` 的 `preHandleMetadata`）。ROOT 用 iptables REDIRECT/TPROXY + fwmark 策略路由（table 2025），覆盖面做不到 100%：tethering、其他 netns、缺 `xt_addrtype` 的内核（同一提交里就有 fallback 分支）都可能漏。漏掉的连接拿到 `198.18.x.x` 直接不通；redir-host 给真实 IP，漏了也能直连出去。

**③ 测试的失败信息就是意图**

`would issue new fake addresses to bypass applications`——发 fake 地址会让未被代理路径覆盖的应用拿到无法使用的地址。

## 怎么判断你遇到的是这个问题

典型症状：

- 开着 ROOT 模式，某个 App 或下载任务卡住、超时，切 VPN 模式就正常
- 内核日志里目标是**真实国内 IP**，DNS 查询页显示的也是真实 IP（fake-ip 下必为 `198.18.x.x`）
- 卡住的连接在规则表里本来有对应域名规则，但那条规则排在 `GEOIP,cn,DIRECT,no-resolve` **之后**

最后一条是根因：GEOIP 按 IP 判国别，国内有节点的 Google 域名（Play 的 GGC CDN、`dl.google.com` 等）解析出的 IP 属 cn，于是被判直连；这条路径不通就超时，后面的域名规则永远轮不到。

检查方法：在配置里搜目标域名，看它的 `DOMAIN-SUFFIX` 规则与第一条 `GEOIP,` 的相对位置。

## 解决方案：JS 覆写前插

把被 GEOIP 抢跑的域名规则提到第一条 `GEOIP,` 之前。覆写文件放在 App 的 `files/mihomo/overrides/`，通过「Subscription Overrides」管理，运行时由内核按顺序套到订阅上（`overrides.ApplyJS`，脚本需定义 `main(config)` 并返回改写后的配置对象）。

```javascript
// 把被 GEOIP,cn 抢跑的 Google Play 域名规则提到最前
// 幂等；组名自动从订阅现有规则读取，订阅换组名也不会指向不存在的策略组

var PLAY_DOMAINS = [
  "xn--ngstr-lra8j.com",      // Play 分发 CDN：rr*---sn-*.<此域名>
  "xn--ngstr-cn-8za9o.com",   // 同上，CN 变体
  "services.googleapis.cn",
  "play.googleapis.com",
  "play.google.com",
  "dl.google.com"             // 订阅常指到「境内谷歌」组（默认 DIRECT），这里改走 Play 组
];

var POLICY_FALLBACK = "📲谷歌商店";

function groupOf(rule) {
  var i = rule.lastIndexOf(",");
  return i < 0 ? "" : rule.substring(i + 1).trim();
}

function main(config) {
  var rules = config.rules;
  if (!Array.isArray(rules) || rules.length === 0) return config;

  // 第一条 GEOIP 规则的位置：它之后的所有域名规则都被它挡住
  var geoIdx = -1;
  for (var i = 0; i < rules.length; i++) {
    if (typeof rules[i] === "string" && /^GEOIP\s*,/i.test(rules[i])) {
      geoIdx = i;
      break;
    }
  }
  if (geoIdx < 0) return config;

  var known = {};
  var groups = config["proxy-groups"] || [];
  for (var g = 0; g < groups.length; g++) {
    if (groups[g] && groups[g].name) known[groups[g].name] = true;
  }

  // 组名取订阅里已有的同域名规则，其次兜底
  var policy = "";
  for (var k = 0; k < rules.length && !policy; k++) {
    var r = rules[k];
    if (typeof r !== "string") continue;
    for (var d = 0; d < PLAY_DOMAINS.length; d++) {
      if (r.indexOf("DOMAIN-SUFFIX," + PLAY_DOMAINS[d] + ",") === 0) {
        policy = groupOf(r);
        break;
      }
    }
  }
  if (!policy || !known[policy]) policy = POLICY_FALLBACK;
  if (!known[policy]) return config;

  var head = rules.slice(0, geoIdx);
  var insert = [];
  for (var p = 0; p < PLAY_DOMAINS.length; p++) {
    var prefix = "DOMAIN-SUFFIX," + PLAY_DOMAINS[p] + ",";
    var exists = false;
    for (var h = 0; h < head.length; h++) {
      if (typeof head[h] === "string" && head[h].indexOf(prefix) === 0) {
        exists = true;
        break;
      }
    }
    if (!exists) insert.push(prefix + policy);
  }

  if (insert.length > 0) {
    config.rules = head.concat(insert, rules.slice(geoIdx));
  }
  return config;
}
```

用法：

1. 设置 → **Subscription Overrides** → Add Override
2. 类型选 **JavaScript**，粘贴上面内容，命名（如 `Play CDN 前插`）；保存时内核会按同一链路校验，语法错误当场报
3. 回到订阅 → 覆写选择 → 勾选它
4. 重载订阅 / 重启代理服务

要点：

- **插入点是第一条 `GEOIP,` 之前**，前面的广告拦截与国内域名规则一律不动
- **组名不硬编码**：先读订阅里同域名规则的目标组，再校验该组确实在 `proxy-groups` 里，否则整段跳过——规则指向不存在的组会让内核配置校验直接失败
- **幂等**：已经在 GEOIP 之前的规则不会重复插入
- 对 VPN 模式（fake-ip）无副作用：前插只是让域名规则更早命中，结果一致

## 不要做的事

**别在设置里把 DNS 模式改成 fake-ip。** 设置页的 `DnsEnhancedModePreference` 确实列了 `fake-ip` 选项，但 ROOT 模式下会被 `rootDNSOption` 盖掉，选了不生效，也不会有任何提示。

**别为这个改 `root_dns.go`。** 删掉那行覆盖确实能恢复订阅的 fake-ip，但会重新引入提交里说的共享池污染、`TestRootDNSMappingRetainsCachedFakeIPLookup` 会红，且需要自行确认 fwmark 劫持覆盖了所有出流。多数「卡」的根因是规则顺序，不是 DNS 模式。
