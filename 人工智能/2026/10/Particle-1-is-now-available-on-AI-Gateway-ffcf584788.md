---
title: "Particle-1 is now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 74
published: "2026-10-28T08:00:00+08:00"
link: "https://vercel.com/changelog/particle-1-is-now-available-on-ai-gateway"
tags: ["Particle-1", "DeepSeek V4.1", "1M上下文"]
---

# Particle-1 is now available on AI Gateway

Particle AI 的 Particle-1 上线 Vercel AI Gateway，基于 DeepSeek V4.1 Flash 后训练，支持1M上下文。

[阅读原文](https://vercel.com/changelog/particle-1-is-now-available-on-ai-gateway)

## 内容

[Particle-1](https://vercel.com/ai-gateway/models/particle-1) from Particle AI is now available on [AI Gateway](https://vercel.com/docs/ai-gateway). It is post-trained on DeepSeek V4.1 Flash, with a focus on completing software engineering tasks using fewer tokens. Particle describes the gains as shorter reasoning, fewer rounds of trial and repair, and more focused exploration.

Use it for debugging, planning code changes, and breaking down multi-step engineering problems. Particle-1 has a 1M-token context window for working with code and extended task histories.

Set `AI_GATEWAY_API_KEY` in your environment. Use `particle/particle-1` as the model name:

To use it in Claude Code, Codex, Cursor, and more, install the latest version of Vercel CLI and run setup:

Then select `particle/particle-1` in the agent. See the [coding agents guide](https://vercel.com/docs/ai-gateway/coding-agents) for details.

Try Particle-1 in the [model playground](https://vercel.com/ai-gateway/models/particle-1).

---

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all language models](https://vercel.com/ai-gateway/models?type=text) available on AI Gateway.

[Read more](https://vercel.com/changelog/particle-1-is-now-available-on-ai-gateway)
