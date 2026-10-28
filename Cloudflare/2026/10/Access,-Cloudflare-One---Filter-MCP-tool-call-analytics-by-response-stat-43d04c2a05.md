---
title: "Access, Cloudflare One - Filter MCP tool-call analytics by response status"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 74
published: "2026-10-28T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-28-mcp-analytics-response-status/"
tags: ["MCP", "tool-call", "Cloudflare"]
---

# Access, Cloudflare One - Filter MCP tool-call analytics by response status

Cloudflare 的 MCP 工具调用分析新增 response_status 参数，可按成功、错误、缓存状态筛选统计。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-28-mcp-analytics-response-status/)

## 内容

MCP tool-call analytics support a `response_status` query parameter on the account, portal, and server timeseries endpoints. Use `success`, `error`, or `cached` to count one status, or `all` to include every status.

The default is `success`. Previously, counts included failed and cached calls. If you need the previous all-status counts, set `response_status=all` explicitly:

```
GET /accounts/{account_id}/access/ai-controls/mcp/analytics/tool-calls/timeseries?response_status=all
```

The response includes the selected `response_status`. Invalid values, including an empty value, return `400`.

For all query parameters and scoped endpoints, refer to [View tool-call analytics](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/#view-tool-call-analytics).
