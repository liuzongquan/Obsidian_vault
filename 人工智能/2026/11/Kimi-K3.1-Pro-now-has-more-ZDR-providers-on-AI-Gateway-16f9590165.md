---
title: "Kimi K3.1 Pro now has more ZDR providers on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 72
published: "2026-11-05T01:00:00+08:00"
link: "https://vercel.com/changelog/kimi-k3-1-pro-now-has-more-zdr-providers-on-ai-gateway"
tags: ["Kimi K3.1 Pro", "1M上下文", "ZDR"]
---

# Kimi K3.1 Pro now has more ZDR providers on AI Gateway

Kimi K3.1 Pro及Highspeed在AI Gateway新增多家零数据保留供应商，支持1M上下文。

[阅读原文](https://vercel.com/changelog/kimi-k3-1-pro-now-has-more-zdr-providers-on-ai-gateway)

## 内容

[Kimi K3.1 Pro](https://vercel.com/ai-gateway/models/kimi-k3.1-pro) and its higher-speed version, [Kimi K3.1 Pro Highspeed](https://vercel.com/ai-gateway/models/kimi-k3.1-pro-highspeed), are now available on [AI Gateway](https://vercel.com/ai-gateway) from more [Zero Data Retention](https://vercel.com/docs/ai-gateway/security-and-compliance/zdr) (ZDR) providers. Until today, [Moonshot AI](https://vercel.com/ai-gateway/models/providers/moonshotai) was the only provider serving either model.

K3.1 Pro improves on earlier Kimi models in coding, 3D modeling, and financial analysis, and can carry long agent runs from a small fix to a full project. Both models have a 1M-token context window and accept image input, and Highspeed suits interactive work like coding agents, where response time matters.

Call either model through the [AI SDK](https://vercel.com/docs/ai-gateway/sdks-and-apis/ai-sdk), the [Chat Completions](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-chat-completions), [Responses](https://vercel.com/docs/ai-gateway/sdks-and-apis/responses), and [Anthropic Messages](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) APIs, or a [coding agent](https://vercel.com/docs/ai-gateway/coding-agents) connected to AI Gateway. For Highspeed, use `moonshotai/kimi-k3.1-pro-highspeed` in place of the model name below.

Use `moonshotai/kimi-k3.1-pro` as the model name:

Setting `zeroDataRetention` in the gateway [provider options](https://vercel.com/docs/ai-gateway/models-and-providers/provider-options) requires ZDR for that request. To require it for every request your team sends, including requests from coding agents, turn on ZDR in the [AI Gateway dashboard settings](https://vercel.com/d?to=%2F%5Bteam%5D%2F%7E%2Fai-gateway%2Fsettings&title=AI+Gateway+Settings). With either one on, AI Gateway routes only to providers with a ZDR agreement. If none is available for the model, the request fails instead of going to a provider without one.

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

Then select `moonshotai/kimi-k3.1-pro` or `moonshotai/kimi-k3.1-pro-highspeed` in the agent. See the [coding agents guide](https://vercel.com/docs/ai-gateway/coding-agents) for details.

Try Kimi K3.1 Pro in the [model playground](https://vercel.com/ai-gateway/models/kimi-k3.1-pro).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all language models](https://vercel.com/ai-gateway/models?type=text) available on AI Gateway.

[Read more](https://vercel.com/changelog/kimi-k3-1-pro-now-has-more-zdr-providers-on-ai-gateway)
