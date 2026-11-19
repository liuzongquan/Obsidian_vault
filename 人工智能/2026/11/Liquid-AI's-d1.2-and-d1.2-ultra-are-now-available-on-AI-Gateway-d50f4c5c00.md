---
title: "Liquid AI's d1.2 and d1.2-ultra are now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 70
published: "2026-11-19T08:00:00+08:00"
link: "https://vercel.com/changelog/liquid-ais-d1-2-and-d1-2-ultra-are-now-available-on-ai-gateway"
tags: ["Liquid AI d1.2", "AI Gateway", "决策模型"]
---

# Liquid AI's d1.2 and d1.2-ultra are now available on AI Gateway

Liquid AI的d1.2与d1.2-ultra决策模型上线Vercel AI Gateway，支持音频输入与边界框输出。

[阅读原文](https://vercel.com/changelog/liquid-ais-d1-2-and-d1-2-ultra-are-now-available-on-ai-gateway)

## 内容

[Liquid AI’s d1.2](https://vercel.com/ai-gateway/models/d1.2) and [d1.2-ultra](https://vercel.com/ai-gateway/models/d1.2-ultra) are now available on AI Gateway with audio input and bounding box support.

These decision models return structured answers instead of generating text. Ask Boolean questions for yes/no probabilities, Choice questions to select a category, or Score questions to rate an input against a rubric. Multiple questions can share the same input in one request.

d1.2 is the faster, lower-cost model. d1.2-ultra is Liquid AI’s most accurate decision model.

Use `liquid/d1.2` or `liquid/d1.2-ultra` as the model name. Before running the examples, set `AI_GATEWAY_API_KEY` to an [AI Gateway API key](https://vercel.com/docs/ai-gateway/authentication-and-byok).

### Classify a voicemail with AI SDK 7

Pass audio as a `file` part in `state`. This example reads `voicemail.flac` and returns the probability that the caller is requesting a refund. It requires `ai` 7.0.136 or later.

For image classification, pass image bytes with the matching media type, such as `image/png`.

### Locate an object with the Decisions API

Box questions return `top` and `bottom` as fractions of the image height, and `left` and `right` as fractions of its width.

This Python example uses the [Decisions API](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions) to locate a signature in `form.png` and print its bounding box:

Decision requests appear in AI Gateway [logs](https://vercel.com/docs/ai-gateway/observability-and-spend/logs) and count toward [budgets](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets).

Learn more in the [decision model documentation](https://vercel.com/docs/ai-gateway/modalities/decision), or [browse all decision models](https://vercel.com/ai-gateway/models?capabilities=decision).

[Read more](https://vercel.com/changelog/liquid-ais-d1-2-and-d1-2-ultra-are-now-available-on-ai-gateway)
