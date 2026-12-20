# Mihomo-Rules

Custom rule sets for Mihomo, featuring precise traffic routing, Apple Intelligence support, and optimized domain-based rules in MRS format.

## Apple Intelligence Rules

适用于 Mihomo 的独立 Domain 规则集。用于将 Apple Intelligence、Siri 和第三方 AI 扩展与 Apple 综合服务独立分流。

## 文件

- `apple-intelligence.mrs`：MRS V1 二进制规则，14 条逻辑规则（以自动构建完成为准）。
- `apple-intelligence.txt`：可审阅、可自行编译的原始域名列表。

## 来源及范围

官方确认的六项：

- `apple-relay.cloudflare.com`、`apple-relay.fastly-edge.com`、`cp4.cloudflare.com`：PCC。
- `apple-relay.apple.com`：AI 扩展。
- `guzzoni.apple.com`、`+.smoot.apple.com`：Siri 及搜索（非 AI 独占）。

补充五项为社区报告中的精确主机，未获苹果官方 AI 专用用途确认：`gateway.icloud.com`（CloudKit 共享网关）、`gspe1-ssl.ls.apple.com`、`apple-relay.akamaized.net`、`apple-relay.mask.apple-dns.net`、`apple-carry-relay.cloudflare.com`。共享端点可能承载非 AI 流量；必要时可从文本源删除并重新编译。

来源：
- https://support.apple.com/zh-tw/101555
- https://github.com/Loyalsoldier/v2ray-rules-dat/issues/504
- https://github.com/stvnzhou86/Apple-SiriAI/blob/main/Apple-SiriAI.list
- https://wiki.metacubex.one/handbook/syntax/

不包含整个 `apple.com`、`icloud.com`、`apple-cloudkit.com`、`icloud-content.com`、`cdn-apple.com` 或 Apple IP 网段，也不代替独立的 OpenAI 规则。

## Mihomo 示例

```yaml
rule-providers:
  apple-intelligence:
    type: http
    behavior: domain
    format: mrs
    url: https://raw.githubusercontent.com/lylxoooooo/Mihomo-Rules/main/apple-intelligence.mrs
    path: ./ruleset/apple-intelligence.mrs
    interval: 86400
rules:
  - RULE-SET,apple-intelligence,Apple Intelligence
  # 后面保留现有 Apple 域名、Apple IP 和其他分流规则
```

`Apple Intelligence` 应替换为已存在的策略组名称或自行定义。将 AI 规则置于 Apple 综合规则之前。注意 DNS、IPv6 及 UDP 的实际路由情况。

重新生成二进制：

```sh
mihomo convert-ruleset domain text apple-intelligence.txt apple-intelligence.mrs
```

二进制结构及匹配测试已通过离线校验；尚未在真实 iPhone 上验证服务资格、连接及登录稳定性。苹果明确指出中国大陆的 PCC 不可用，本规则不能保证绕过服务侧地区资格限制。

## 自动构建

新增 `api-siri-prod.apple.com`：来自实际连接日志，作为待验证的 Siri 补充端点。修改文本后 GitHub Actions 自动调用官方 Mihomo 编译并提交 MRS；构建成功前二进制仍可能是旧版。

实验性补充：`mask-api.icloud.com`（隐私中继相关共享端点，来自实际连接日志，尚未确认是 AI 必需端点）。

## 花云规则对齐

根据用户提供的 Flower_SS.conf 中 Apple Intelligence 段，将八项域名统一为后缀匹配，并新增 `apple-ready.fastly-edge.com`。保留其余六项精确匹配规则。该新增域名来自机场配置，并非苹果官方确认。未扩大到整个 Apple 或 iCloud 域名，未修改 UDP 策略。
