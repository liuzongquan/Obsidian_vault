---
title: "Cloudflare Tunnel, Cloudflare Tunnel for SASE - Cloudflare Tunnel supports URL normalization"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-10-22T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflared-path-normalization/"
tags: ["Cloudflare Tunnel", "URL规范化"]
---

# Cloudflare Tunnel, Cloudflare Tunnel for SASE - Cloudflare Tunnel supports URL normalization

Cloudflare Tunnel自2026.10.0起可在匹配入站规则前规范化URL，2027年1月起默认开启。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflared-path-normalization/)

## 内容

Starting from version `2026.10.0`, [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) can normalize URLs before matching ingress rules. This improves security for tunnels with rules that require Cloudflare Access validation. The URL path sent to your origin stays the same.

In three months, starting 2027-01-25, new `cloudflared` releases will turn on URL normalization by default. Test your path-based routing before that date, as this change may affect which ingress rule matches a request. Configurations without rules requiring Access validation are unaffected.

This setting is currently off by default. To turn it on, run:

```
cloudflared tunnel --disable-path-normalization=false run <TUNNEL_NAME_OR_UUID>
```

Alternatively, set `TUNNEL_DISABLE_PATH_NORMALIZATION=false` on each `cloudflared` replica and restart it.

For more information, refer to [ingress matching](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/configuration-file/#how-traffic-is-matched) and [Access validation at the origin](https://developers.cloudflare.com/tunnel/reference/origin-parameters/#access).
