---
title: "Muse Wonder now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 78
published: "2026-10-12T08:00:00+08:00"
link: "https://vercel.com/changelog/muse-wonder-now-available-on-ai-gateway"
tags: ["Muse Wonder", "AI Gateway", "1M上下文"]
---

# Muse Wonder now available on AI Gateway

Meta的Muse Wonder上线Vercel AI Gateway，支持100万token上下文与文本、图像、PDF输入。

[阅读原文](https://vercel.com/changelog/muse-wonder-now-available-on-ai-gateway)

## 内容

[Muse Wonder from Meta](https://vercel.com/ai-gateway/models/muse-wonder-1.0) is now available on AI Gateway. The model is designed for coding, long-running agents, and computer use. It can plan multi-step tasks, delegate work to sub-agents, and recover from errors as work progresses.

Muse Wonder has a 1M-token context window and supports text, image, and PDF input, tool calling, and structured output. Agents can work with code, screenshots, and documents in the same workflow.

You can access the model through AI Gateway with one API key, without creating a separate Meta account.

Set `AI_GATEWAY_API_KEY` in your environment, then use `meta/muse-wonder-1.0` as the model name:

For coding agents, run `npx vercel ai-gateway setup` and select `meta/muse-wonder-1.0` in your agent's model settings.

Try Muse Wonder in the [model playground](https://vercel.com/ai-gateway/models/muse-wonder-1.0), or explore the [model catalog](https://vercel.com/ai-gateway/models).

AI Gateway provides one API for calling models, tracking usage and cost, and configuring routing, retries, and failover. You can use an [AI Gateway API key](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys) or [bring your own provider key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok).

[Read more](https://vercel.com/changelog/muse-wonder-now-available-on-ai-gateway)
