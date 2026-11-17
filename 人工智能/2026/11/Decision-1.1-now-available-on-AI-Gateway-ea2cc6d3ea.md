---
title: "Decision-1.1 now available on AI Gateway"
source: "Vercel News"
category: "人工智能"
score: 70
published: "2026-11-17T08:00:00+08:00"
link: "https://vercel.com/changelog/decision-1-1-now-available-on-ai-gateway"
tags: ["Decision-1.1", "结构化输出", "AI Gateway"]
---

# Decision-1.1 now available on AI Gateway

微软AI的Decision-1.1模型上线Vercel AI Gateway，返回布尔、选项和评分等结构化判定结果。

[阅读原文](https://vercel.com/changelog/decision-1-1-now-available-on-ai-gateway)

## 内容

[Decision-1.1](https://vercel.com/ai-gateway/models/decision-1.1) from Microsoft AI is now available on AI Gateway.

The decision model returns structured answers instead of free-form text for tasks such as routing support requests, selecting the next step in a workflow, or grading AI responses.

* **Boolean:** the probability that a condition is true
* **Choice:** a selected category and probabilities for each option
* **Score:** a numerical rating on a scale you define

Multiple questions can share the same input in one request.

Decision-1.1 accepts the same request format as Decision-1. To switch, change the model ID to `microsoft/decision-1.1`.

Call it through the [AI SDK](https://ai-sdk.dev/docs/ai-sdk-core/decisions), the [OpenAI-compatible Decisions API](https://vercel.com/docs/ai-gateway/sdks-and-apis/openai-decisions), or the [AI CLI](https://github.com/vercel-labs/ai-cli). The examples below require `ai` 7.0.128 or later for TypeScript, or the OpenAI Python SDK 3.26.0 or later for Python.

Decision requests appear in [request logs](https://vercel.com/docs/ai-gateway/observability-and-spend/logs), count toward [budgets](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets), and support [decision fallbacks](https://vercel.com/docs/ai-gateway/models-and-providers/decision-fallbacks).

Try Decision-1.1 in the [model playground](https://vercel.com/ai-gateway/models/decision-1.1), or see the [decision models documentation](https://vercel.com/docs/ai-gateway/modalities/decision) for request formats and question types.

[Read more](https://vercel.com/changelog/decision-1-1-now-available-on-ai-gateway)
