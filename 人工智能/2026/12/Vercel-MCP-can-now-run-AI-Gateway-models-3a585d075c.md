---
title: "Vercel MCP can now run AI Gateway models"
source: "Vercel News"
category: "人工智能"
score: 72
published: "2026-12-03T01:46:00+08:00"
link: "https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models"
tags: ["Vercel MCP", "AI Gateway", "Agent工具"]
---

# Vercel MCP can now run AI Gateway models

Vercel MCP新增四个工具，支持Agent直接调用AI Gateway的文本、图像、决策和抽取模型。

[阅读原文](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models)

## 内容

You can now use [Vercel MCP](https://vercel.com/docs/agent-resources/vercel-mcp) to run [AI Gateway](https://vercel.com/docs/ai-gateway) models directly from your agent.

Vercel MCP adds four tools:

* `generate_ai_gateway_text` sends a conversation to any AI Gateway text model and returns its reply.
* `generate_ai_gateway_image` creates up to 4 images from a text prompt, with size, quality, and output format options.
* `generate_ai_gateway_decision` asks a [decision model](https://vercel.com/docs/ai-gateway/modalities/decision) typed questions about one input and returns choices, scores, and boolean probabilities, for classification, routing, verification, and scoring.
* `generate_ai_gateway_extraction` uses an [extraction model](https://vercel.com/docs/ai-gateway/modalities/extraction) to pull typed field values from text, PDFs, and images.

Your agent can chain the tools in one session, such as generating images and then scoring them with a decision call. Try a prompt like this:

The tools authenticate with your existing Vercel MCP sign-in, so you don't need a separate API key. Usage comes out of your team's AI Gateway credits.

To get started, add Vercel MCP to your AI clients (e.g., Claude Code) across all your projects:

Read the [Vercel MCP AI Gateway tools reference](https://vercel.com/docs/agent-resources/vercel-mcp/tools/ai-gateway) to learn more.

[Read more](https://vercel.com/changelog/vercel-mcp-can-now-run-ai-gateway-models)
