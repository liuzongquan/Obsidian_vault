---
title: "MCP Events support in Vercel Connect is now in public beta"
source: "Vercel News"
category: "行业资讯"
score: 72
published: "2026-10-15T08:00:00+08:00"
link: "https://vercel.com/changelog/mcp-events-support-in-vercel-connect-is-now-in-public-beta"
tags: ["MCP Events", "Vercel Connect", "Webhook"]
---

# MCP Events support in Vercel Connect is now in public beta

Vercel Connect 支持 MCP Events 公测，应用与代理可订阅兼容 MCP 服务器的 webhook 事件并由 Connect 验证投递。

[阅读原文](https://vercel.com/changelog/mcp-events-support-in-vercel-connect-is-now-in-public-beta)

## 内容

[Vercel Connect](https://vercel.com/connect) now supports MCP Events in public beta, allowing your apps and agents to subscribe to webhook events from compatible MCP servers. Build agents for tasks like summarizing new messages, reviewing newly created issues, or responding to document feedback.

Connect creates subscriptions on the MCP server and renews them automatically as needed, verifying the server’s webhooks and forwarding events to your application using authenticated delivery.

You can use the Connect SDK to subscribe to MCP events:

type: embedded-entry-inline id: 4OcwkT5TX5v1h28r0qLS1C
At your delivery endpoint, use the SDK to verify that each delivery came from Connect before acknowledging receipt:

type: embedded-entry-inline id: 2B5UlAEUePpGMQg3S2hD1L

You can also expose [AI SDK](https://ai-sdk.dev/docs/reference/ai-sdk-core/mcp-events#managed-subscriptions) event discovery and subscription APIs as agent tools, using Connect’s MCP Events adapter to manage subscriptions.

In [eve](https://eve.dev/docs/connections/mcp), enabling events on an MCP connection gives agents tools to discover the server’s events and use Connect to create, inspect, or stop subscriptions.

Read the [Vercel Connect quickstart](https://vercel.com/docs/connect/quickstart) for SDK setup and authentication.

[Read more](https://vercel.com/changelog/mcp-events-support-in-vercel-connect-is-now-in-public-beta)
