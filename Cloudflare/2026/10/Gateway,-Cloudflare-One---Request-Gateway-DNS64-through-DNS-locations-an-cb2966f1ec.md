---
title: "Gateway, Cloudflare One - Request Gateway DNS64 through DNS locations and EDNS"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-10-13T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-13-gateway-dns64-opt-in/"
tags: ["Cloudflare Gateway", "DNS64"]
---

# Gateway, Cloudflare One - Request Gateway DNS64 through DNS locations and EDNS

Cloudflare Gateway 现可通过 DNS location 设置或 EDNS 选项请求 DNS64 合成。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-13-gateway-dns64-opt-in/)

## 内容

You can now request DNS64 through Cloudflare Gateway DNS location settings or Extension Mechanisms for DNS (EDNS) options.

DNS64 synthesizes `AAAA` records from `A` records for IPv6-only networks. These networks require network address translation from IPv6 to IPv4 (NAT64).

Turn on **Enable DNS64** for a location, or include an empty EDNS option `65051` in individual queries. Both mechanisms support UDP, TCP, DNS over TLS (DoT), and DNS over HTTPS (DoH).

For example, request DNS64 through EDNS with `dig`:

```
dig @"<DNS_RESOLVER_IP>" ipv4only.arpa AAAA +ednsopt=65051 +short
```

The existing `cf-dns-options: dns64` DoH header remains supported independently. DNS64 is off by default. Each mechanism independently requests synthesis.

For configuration, API update behavior, and request examples, refer to [DNS64](https://developers.cloudflare.com/cloudflare-one/traffic-controls/resolver-endpoints/dns64/).
