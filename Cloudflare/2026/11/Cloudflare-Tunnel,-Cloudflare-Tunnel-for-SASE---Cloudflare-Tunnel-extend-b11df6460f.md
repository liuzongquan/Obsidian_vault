---
title: "Cloudflare Tunnel, Cloudflare Tunnel for SASE - Cloudflare Tunnel extends URL normalization"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-11-12T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-12-cloudflared-matrix-path-parameters/"
tags: ["Cloudflare Tunnel", "URL规范化", "路径参数"]
---

# Cloudflare Tunnel, Cloudflare Tunnel for SASE - Cloudflare Tunnel extends URL normalization

Cloudflare Tunnel 2026.11.0将分号路径参数纳入URL规范化，2027年2月起默认开启。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-12-cloudflared-matrix-path-parameters/)

## 内容

Starting from version `2026.11.0`, [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) extends the [URL normalization introduced in `2026.10.0`](https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflared-path-normalization/). Normalization now handles semicolon-delimited path parameters before matching ingress rules. This improves security for tunnels with rules that require Cloudflare Access validation. The URL path sent to your origin stays the same.

Starting 2027-02-08, new `cloudflared` releases will turn on URL normalization by default. This replaces the previously announced date of 2027-01-25, giving you time to test the updated behavior. Upgrade to version `2026.11.0` or later and test your path-based routing before that date, including rules that match paths containing semicolons. Configurations without rules requiring Access validation are unaffected.

This setting is currently off by default. To turn it on, run:

```
cloudflared tunnel --disable-path-normalization=false run <TUNNEL_NAME_OR_UUID>
```

Alternatively, set `TUNNEL_DISABLE_PATH_NORMALIZATION=false` on each `cloudflared` replica and restart it.

For more information, refer to [ingress matching](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/configuration-file/#how-traffic-is-matched) and [Access validation at the origin](https://developers.cloudflare.com/tunnel/reference/origin-parameters/#access).
