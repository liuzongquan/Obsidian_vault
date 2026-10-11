---
title: "Agents - Cloudflare API MCP server serves Cloudflare skills"
source: "Cloudflare Developers"
category: "技术工程"
score: 74
published: "2026-10-10T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-10-cloudflare-mcp-skills/"
tags: ["Cloudflare MCP", "Skills扩展", "Agent工具"]
---

# Agents - Cloudflare API MCP server serves Cloudflare skills

Cloudflare API MCP服务器现通过Skills扩展对外提供Cloudflare技能，客户端可用skills/list发现并读取。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-10-cloudflare-mcp-skills/)

## 内容

The [Cloudflare API MCP server](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/#cloudflare-api-mcp-server) now serves [Cloudflare skills ↗︎](https://github.com/cloudflare/skills) through the [Skills over MCP extension ↗︎](https://modelcontextprotocol.io/extensions/skills/overview). MCP clients that support the extension discover the skills with `skills/list` and read their files at `skill://<name>/<path>`.

To use them, add `https://mcp.cloudflare.com/mcp` to an [MCP client that supports the extension ↗︎](https://modelcontextprotocol.io/extensions/client-matrix).
