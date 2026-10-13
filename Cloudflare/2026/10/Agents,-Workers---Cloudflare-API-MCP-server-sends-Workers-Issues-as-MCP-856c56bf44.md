---
title: "Agents, Workers - Cloudflare API MCP server sends Workers Issues as MCP Events"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 78
published: "2026-10-13T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-13-cloudflare-mcp-events/"
tags: ["Cloudflare MCP", "Workers Issues", "MCP Events"]
---

# Agents, Workers - Cloudflare API MCP server sends Workers Issues as MCP Events

Cloudflare API MCP服务器将Workers Issues作为MCP Events推送，Agent可订阅Webhook事件无需轮询。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-13-cloudflare-mcp-events/)

## 内容

[Workers Issues](https://developers.cloudflare.com/workers/observability/issues/) provides built-in error monitoring for Cloudflare Workers. It detects production failures and groups related failures into issues without an SDK or application wrapper.

The [Cloudflare API MCP server](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/#cloudflare-api-mcp-server) now sends these issues as [MCP Events ↗︎](https://github.com/modelcontextprotocol/experimental-ext-triggers-events), the first event it exposes. MCP clients discover `cloudflare.alert.workers_observability_real_time_issue` with `events/list` and subscribe with `events/subscribe`, scoped to an account or a single Worker. When Issues detects a new or recurring issue, the server posts a signed event to the client's webhook, so an agent can start investigating without polling.

To use it, [enable Issues](https://developers.cloudflare.com/workers/observability/issues/#enable-issues) on your Worker and connect `https://mcp.cloudflare.com/mcp` with the Notifications Write and Workers Observability Write permissions to a client that supports MCP Events webhooks.
