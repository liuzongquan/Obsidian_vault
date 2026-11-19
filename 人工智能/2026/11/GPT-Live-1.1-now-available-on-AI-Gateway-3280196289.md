---
title: "GPT-Live 1.1 now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 80
published: "2026-11-19T08:00:00+08:00"
link: "https://vercel.com/changelog/gpt-live-1-1-now-available-on-ai-gateway"
tags: ["GPT-Live 1.1", "全双工语音", "AI Gateway"]
---

# GPT-Live 1.1 now available on AI Gateway

Vercel AI Gateway 上线 OpenAI GPT-Live 1.1 全双工语音模型，支持打断与客户端委派。

[阅读原文](https://vercel.com/changelog/gpt-live-1-1-now-available-on-ai-gateway)

## 内容

[GPT-Live 1.1 from OpenAI](https://vercel.com/ai-gateway/models/gpt-live-1.1) is now available on AI Gateway.

GPT-Live 1.1 is a full-duplex voice model, so it listens while it speaks and a caller can pause, interrupt, or add detail mid-reply. Compared with the previous GPT-Live model, it transcribes speech more accurately and keeps a more consistent accent and voice across languages. It uses the same Live endpoint and client delegation, so an existing GPT-Live integration only needs the new model ID.

### Simple example without delegation

Run `openai/gpt-live-1.1` by itself:

### Delegate work and keep talking

Turn on client delegation, and use the session instructions to tell GPT-Live 1.1 when to ask for help. It asks by sending delegation-created. Answer with any text model on AI Gateway and return the result on the commentary channel for GPT-Live to speak. This example uses openai/gpt-6.2-sol and builds on the session above:

Your application controls delegated work and its permissions, confirmations, and cancellation. Delegated model requests are billed separately through AI Gateway, and voice-session usage continues while they run. These snippets omit the WebSocket connection, event parsing, transcript assembly, audio streaming, and shutdown. See the [GPT-Live guide](https://vercel.com/docs/ai-gateway/modalities/realtime/gpt-live) for connection setup, audio streaming, and complete examples.

Try GPT-Live 1.1 in the [model playground](https://vercel.com/ai-gateway/models/gpt-live-1.1).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all models](https://vercel.com/ai-gateway/models) available on AI Gateway.

[Read more](https://vercel.com/changelog/gpt-live-1-1-now-available-on-ai-gateway)
