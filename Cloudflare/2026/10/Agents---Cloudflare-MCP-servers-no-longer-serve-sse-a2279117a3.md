---
title: "Agents - Cloudflare MCP servers no longer serve /sse"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 72
published: "2026-10-22T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflare-mcp-servers-retire-sse/"
tags: ["MCP服务器", "/sse弃用", "Cloudflare"]
---

# Agents - Cloudflare MCP servers no longer serve /sse

Cloudflare产品级MCP服务器仅保留/mcp端点，访问/sse将返回410并提示新地址。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflare-mcp-servers-retire-sse/)

## 内容

Cloudflare's [product-specific MCP servers](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/#product-specific-mcp-servers) now serve only `/mcp`. A request to `/sse` returns `410 Gone` with the server's `/mcp` URL, which most MCP clients show in their connection error.

If your MCP client is configured with an `/sse` URL, change it to `/mcp`, for example `https://docs.mcp.cloudflare.com/mcp`. If you signed in through `/sse`, your client asks you to sign in again. Connections that already use `/mcp` are not affected.
