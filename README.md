# norain-rules

Personal proxy rule/override, design for Mihomo/Stash.

## Stash 覆写

| 覆写 | 内容 | 安装 |
| --- | --- | --- |
| [`stash.stoverride`](override/stash.stoverride) | 策略组、规则集和流量分流 | [GitHub](https://link.stash.ws/install-override/raw.githubusercontent.com/StarWishsama/norain-rules/refs/heads/main/override/stash.stoverride) · [jsDelivr Fastly](https://link.stash.ws/install-override/fastly.jsdelivr.net/gh/StarWishsama/norain-rules@main/override/stash.stoverride) |
| [`dns.stoverride`](override/dns.stoverride) | DNS 分流、节点域名解析和 Fake IP 例外 | [GitHub](https://link.stash.ws/install-override/raw.githubusercontent.com/StarWishsama/norain-rules/refs/heads/main/override/dns.stoverride) · [jsDelivr Fastly](https://link.stash.ws/install-override/fastly.jsdelivr.net/gh/StarWishsama/norain-rules@main/override/dns.stoverride) |

搭配使用时，在 Stash 中先应用通用覆写，再应用 DNS 覆写。原来只启用通用覆写的配置，更新后需同时启用 DNS 覆写才能继续使用本仓库的 DNS 策略。

DNS 覆写可单独启用，自带其引用的规则集。它启用了 `follow-rule`，解析服务器的出站由当前配置的分流规则决定。需要按域名集合分流和过滤 Fake IP 的 Stash 版本，参见 [Stash DNS 文档](https://stash.wiki/features/dns-server)。

国内厂商 DNS 和路由器解析策略参考 [VirgilClyne DNS 覆写](https://github.com/VirgilClyne/GetSomeFries/blob/main/stoverride/DNS.stoverride)。
