---
title: "Muse Ember now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 75
published: "2026-11-09T08:00:00+08:00"
link: "https://vercel.com/changelog/muse-ember-now-available-on-ai-gateway"
tags: ["Muse Ember", "Meta", "1M上下文"]
---

# Muse Ember now available on AI Gateway

Meta轻量推理模型Muse Ember上线Vercel AI Gateway，支持文本图像视频输入与1M token上下文。

[阅读原文](https://vercel.com/changelog/muse-ember-now-available-on-ai-gateway)

## 内容

[Muse Ember](https://vercel.com/ai-gateway/models/muse-ember) from [Meta](https://vercel.com/ai-gateway/models/providers/meta) is now available on [AI Gateway](https://vercel.com/ai-gateway). It is a lightweight reasoning model for the high-volume parts of an agent run, such as coding sub-tasks, tool calls, and document analysis.

Muse Ember handles the bounded tasks agents repeat many times in a single run, like implementing a helper function, calling a tool, or summarizing a document.

The model accepts text, image, and video input with a 1M-token context window, so an agent can pass it code, screenshots, documents, and clips in the same run. Tool calling lets your application feed each result into the next step. Reasoning effort is adjustable from `minimal` to `max`.

Call it through the [AI SDK](https://vercel.com/docs/ai-gateway/sdks-and-apis/ai-sdk), the [Chat Completions](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-chat-completions), [Responses](https://vercel.com/docs/ai-gateway/sdks-and-apis/responses), and [Anthropic Messages](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) APIs, or a [coding agent](https://vercel.com/docs/ai-gateway/coding-agents) connected to AI Gateway.

Use `meta/muse-ember` as the model name:

To use it in Claude Code, Codex, Cursor, and more, install the latest Vercel CLI and run setup:

Then select `meta/muse-ember` in the agent. See the [coding agents guide](https://vercel.com/docs/ai-gateway/coding-agents) for details.

Try Muse Ember in the [model playground](https://vercel.com/ai-gateway/models/muse-ember).

AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime. It includes built-in [custom reporting](https://vercel.com/changelog/custom-reporting-ai-gateway), [Zero Data Retention support](https://vercel.com/blog/zdr-on-ai-gateway), [budgets for API keys](https://vercel.com/docs/ai-gateway/authentication-and-byok/api-keys), [routing rules](https://vercel.com/docs/ai-gateway/models-and-providers/routing-rules), and more.

AI Gateway reflects provider pricing with no markup and does not charge a platform fee on inference, including on [Bring Your Own Key](https://vercel.com/docs/ai-gateway/authentication-and-byok/byok) (BYOK) requests.

You can view [all language models](https://vercel.com/ai-gateway/models?type=text) available on AI Gateway.

[Read more](https://vercel.com/changelog/muse-ember-now-available-on-ai-gateway)
