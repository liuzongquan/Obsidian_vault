---
title: "Agents - Cloudflare API MCP server now supports step-up authorization"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 70
published: "2026-10-19T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-19-cloudflare-mcp-step-up/"
tags: ["MCP", "step-up授权", "Cloudflare"]
---

# Agents - Cloudflare API MCP server now supports step-up authorization

Cloudflare API MCP Server 支持 step-up 授权，先授予最小 scope，按需在工具调用时追加授权。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-19-cloudflare-mcp-step-up/)

## 内容

The [Cloudflare API MCP server](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/#cloudflare-api-mcp-server) now supports [step-up authorization ↗︎](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization#step-up-authorization-flow).

Grant only the required scopes when you connect, then authorize more on demand as your agent performs a task. When a tool call needs a scope you have not granted, the server returns an [`insufficient_scope` challenge ↗︎](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization#scope-challenge-handling) naming it, and your MCP client asks you to approve it. Scopes you already granted are kept.

To start with the least access, choose **Minimal** on the consent page when you connect `https://mcp.cloudflare.com/mcp`. Refer to [authorization in MCP](https://developers.cloudflare.com/agents/model-context-protocol/protocol/authorization/).

Available now in all MCP clients that support step-up authorization.
