---
title: "Agents can now manage AI Gateway through Vercel MCP"
source: "Vercel News"
category: "人工智能"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://vercel.com/changelog/agents-can-now-manage-ai-gateway-through-vercel-mcp"
tags: ["Vercel MCP", "AI Gateway", "虚拟模型"]
---

# Agents can now manage AI Gateway through Vercel MCP

Vercel 允许 Agent 通过 MCP 管理 AI Gateway，可用自然语言创建虚拟模型、配置路由规则和支出预算。

[阅读原文](https://vercel.com/changelog/agents-can-now-manage-ai-gateway-through-vercel-mcp)

## 内容

Your agent can now manage [AI Gateway](https://vercel.com/docs/ai-gateway) through [Vercel MCP](https://vercel.com/docs/agent-resources/vercel-mcp). Ask it in plain language to:

* [**Manage virtual models**](https://vercel.com/docs/ai-gateway/models-and-providers/virtual-models): Create reusable model IDs with saved settings, then list, inspect, update, or restore them.
* [**Configure routing rules**](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules): View, add, and update team-wide rules that redirect requests to another model or block them.
* [**Set spending budgets**](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets): View and set budgets for your team, projects, and members, and configure defaults.

To create a virtual model, for example, ask your agent:

> Create a virtual model named coding-agent that uses anthropic/claude-opus-5.5 with Zero Data Retention enabled.

Your apps and coding agents using AI Gateway can then use `vmc/coding-agent` as the model ID. You can change its model or settings later without updating those clients or redeploying your app.

To get started, [connect your agent to Vercel MCP](https://vercel.com/docs/agent-resources/vercel-mcp) with team-level access and the required AI Gateway permissions. Your Vercel team permissions still apply.

[Read more](https://vercel.com/changelog/agents-can-now-manage-ai-gateway-through-vercel-mcp)
