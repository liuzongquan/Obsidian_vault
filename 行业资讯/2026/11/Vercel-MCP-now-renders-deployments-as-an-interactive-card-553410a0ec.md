---
title: "Vercel MCP now renders deployments as an interactive card"
source: "Vercel News"
category: "行业资讯"
score: 72
published: "2026-11-03T01:05:00+08:00"
link: "https://vercel.com/changelog/monitor-vercel-deployments-in-chatgpt"
tags: ["Vercel MCP", "ChatGPT", "部署卡片"]
---

# Vercel MCP now renders deployments as an interactive card

Vercel MCP支持在ChatGPT等客户端以交互卡片展示部署状态、构建日志与源码信息。

[阅读原文](https://vercel.com/changelog/monitor-vercel-deployments-in-chatgpt)

## 内容

[Vercel MCP](https://vercel.com/docs/agent-resources/vercel-mcp) can now show your deployments as an interactive card inside ChatGPT and other chat clients that support [MCP Apps](https://vercel.com/kb/guide/ai-sdk-mcp-apps).

The card shows live deployment status, build logs, and source and commit details, with a Visit button once the deployment URL is ready. You can send logs into the chat to debug with the model, or open the fullscreen view to read them beneath the card. For repositories linked to multiple projects, a project list lets you switch between them.

The card is Vercel MCP's first MCP App, built on the MCP Apps extension. Clients without app support receive the deployment state, preview URL, and commit as text instead. The `open_deployments` tool looks up deployments by project, repository, or commit, with environment filtering. ChatGPT connects to Vercel MCP through its [Connectors setup](https://vercel.com/changelog/chatgpt-is-now-supported-on-vercel-mcp).

[Read more](https://vercel.com/changelog/monitor-vercel-deployments-in-chatgpt)
