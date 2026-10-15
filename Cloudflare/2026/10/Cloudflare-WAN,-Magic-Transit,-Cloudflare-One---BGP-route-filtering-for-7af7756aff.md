---
title: "Cloudflare WAN, Magic Transit, Cloudflare One - BGP route filtering for IPsec and GRE tunnels"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 65
published: "2026-10-15T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-15-bgp-filter-profiles/"
tags: ["BGP过滤", "Magic Transit", "IPsec"]
---

# Cloudflare WAN, Magic Transit, Cloudflare One - BGP route filtering for IPsec and GRE tunnels

Cloudflare WAN 与 Magic Transit 隧道新增 BGP 导入导出过滤配置。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-15-bgp-filter-profiles/)

## 内容

Cloudflare WAN and Magic Transit IPsec and GRE tunnels now support BGP import and export filtering.

Create reusable filter profiles that specify an `allow` or `deny` action and a list of Classless Inter-Domain Routing (CIDR) targets with exact, more-specific, or prefix-length matching. Each tunnel supports one import filter and one export filter.

You can create and assign profiles through the dashboard, API, or Terraform. Profile changes apply without resetting the BGP session.

For configuration details, refer to:

* [Filter BGP routes for Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/configuration/how-to/configure-routes/#filter-bgp-routes)
* [Filter BGP routes for Magic Transit](https://developers.cloudflare.com/magic-transit/how-to/configure-routes/#filter-bgp-routes)
