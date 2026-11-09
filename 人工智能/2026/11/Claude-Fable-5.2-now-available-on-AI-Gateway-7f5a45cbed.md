---
title: "Claude Fable 5.2 now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 75
published: "2026-11-09T08:00:00+08:00"
link: "https://vercel.com/changelog/claude-fable-5-2-now-available-on-ai-gateway"
tags: ["Claude Fable 5.2", "AI Gateway", "数据保留"]
---

# Claude Fable 5.2 now available on AI Gateway

Claude Fable 5.2上线Vercel AI Gateway，支持多档推理力度但要求数据保留、不支持ZDR。

[阅读原文](https://vercel.com/changelog/claude-fable-5-2-now-available-on-ai-gateway)

## 内容

[Claude Fable 5.2](https://vercel.com/ai-gateway/models/claude-fable-5.2) from [Anthropic](https://vercel.com/ai-gateway/models/providers/anthropic) is now available on [AI Gateway](https://vercel.com/ai-gateway).

Fable 5.2 is built for open-ended technical work and improves on earlier Fable models in coding, reasoning, and vision. It can run long, ambiguous tasks unattended, and works as an orchestrator that hands simpler tasks to smaller models, or as an advisor that other Claude models consult on harder problems. It also communicates more clearly and generates output faster than earlier Fable models. Effort runs from `low` to `max`, with `high` as the API default.

Fable 5.2 has cybersecurity and biology safety classifiers enabled. Access to Claude Fable 5.2 requires data retention. Anthropic does not support [Zero Data Retention](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) for the model. Prompts and completions are retained for 30 days and are not used to train Claude. If your team has ZDR turned on, AI Gateway returns an error instead of sending the request to Fable 5.2.

To keep requests served when a classifier is triggered, use [model fallbacks](https://vercel.com/docs/ai-gateway/models-and-providers/model-fallbacks). Add a `models` array to `providerOptions.gateway`, and AI Gateway tries each model in order when the cybersecurity classifier declines a request.

Call it through the [AI SDK](https://vercel.com/docs/ai-gateway/sdks-and-apis/ai-sdk), the [Chat Completions](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-chat-completions), [Responses](https://vercel.com/docs/ai-gateway/sdks-and-apis/responses), and [Anthropic Messages](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) APIs, or a [coding agent](https://vercel.com/docs/ai-gateway/coding-agents) connected to AI Gateway. Use `anthropic/claude-fable-5.2` as the model name:

This request falls back to Opus 5.5, then Sonnet 5.5, if the cybersecurity classifier declines it. The `models` option works the same way on every AI Gateway API format.

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

Try Claude Fable 5.2 in the [model playground](https://vercel.com/ai-gateway/models/claude-fable-5.2).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all language models](https://vercel.com/ai-gateway/models?type=text) available on AI Gateway.

[Read more](https://vercel.com/changelog/claude-fable-5-2-now-available-on-ai-gateway)
