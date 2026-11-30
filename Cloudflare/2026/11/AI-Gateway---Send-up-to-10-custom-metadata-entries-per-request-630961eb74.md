---
title: "AI Gateway - Send up to 10 custom metadata entries per request"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-11-30T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-30-custom-metadata-limit/"
tags: ["AI Gateway", "自定义元数据", "Cloudflare"]
---

# AI Gateway - Send up to 10 custom metadata entries per request

Cloudflare AI Gateway将单请求自定义元数据上限从5条提至10条，可用于日志过滤与动态路由。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-30-custom-metadata-limit/)

## 内容

AI Gateway now saves up to 10 [custom metadata](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/) entries per request, up from five. You can use the extra entries in log filtering, spend limits and dynamic routing conditions.

Metadata that AI Gateway adds, such as the Access user ID [`cf.user_id`](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/#reserved-metadata), no longer counts toward the limit and no longer replaces your last entry.

Custom metadata can be up to 12,288 bytes (12 KB) per request. If it is larger, AI Gateway removes entries from the end until the rest fit.

```
--header 'cf-aig-metadata: {"team": "AI", "user": 12345, "project": "chat", "cost_center": "cc-42", "env": "prod", "region": "us", "tier": "pro"}'
```

For details, refer to [Custom metadata](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/).
