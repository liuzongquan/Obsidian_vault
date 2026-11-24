---
title: "Inkling 2 Mini now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 75
published: "2026-11-24T08:00:00+08:00"
link: "https://vercel.com/changelog/inkling-2-mini-now-available-on-ai-gateway"
tags: ["Inkling 2 Mini", "Thinking Machines", "1M上下文"]
---

# Inkling 2 Mini now available on AI Gateway

Thinking Machines的Inkling 2 Mini上线Vercel AI Gateway，264亿总参数、34亿激活、1M上下文窗口。

[阅读原文](https://vercel.com/changelog/inkling-2-mini-now-available-on-ai-gateway)

## 内容

[Inkling 2 Mini from Thinking Machines](https://vercel.com/ai-gateway/models/inkling-2-mini) is now available on AI Gateway. The small multimodal reasoning model is built for agentic coding, tool use, and knowledge work, with text and image inputs and text output.

Inkling 2 Mini has 26.4 billion total parameters and 3.4 billion active per token. The model runs its middle layers more than once for every token, which lets it reason further before writing anything down and often reach an answer with fewer reasoning tokens. Like Inkling 2 Small, it is strongest on long-running agentic tasks.

The model has a 1M-token context window, and reasoning effort can be set from `none` through `max`.

Use `thinkingmachines/inkling-2-mini` as the model name:

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

Then select `thinkingmachines/inkling-2-mini` in the agent. See the [coding agents guide](https://vercel.com/docs/ai-gateway/coding-agents) for details.

Try Inkling 2 Mini in the [model playground](https://vercel.com/ai-gateway/models/inkling-2-mini).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all language models](https://vercel.com/ai-gateway/models?type=text) available on AI Gateway.

[Read more](https://vercel.com/changelog/inkling-2-mini-now-available-on-ai-gateway)
