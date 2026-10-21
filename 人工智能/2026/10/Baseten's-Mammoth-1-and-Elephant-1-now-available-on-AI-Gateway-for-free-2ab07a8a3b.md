---
title: "Baseten's Mammoth-1 and Elephant-1 now available on AI Gateway for free"
source: "Vercel News"
category: "人工智能"
score: 74
published: "2026-10-21T08:00:00+08:00"
link: "https://vercel.com/changelog/basetens-mammoth-1-and-elephant-1-now-available-on-ai-gateway-for-free"
tags: ["Mammoth-1", "Elephant-1", "AI Gateway"]
---

# Baseten's Mammoth-1 and Elephant-1 now available on AI Gateway for free

Baseten 的决策模型 Mammoth-1（27B）与 Elephant-1（9B）上线 Vercel AI Gateway，10月27日前免费，支持16k上下文与分类打分。

[阅读原文](https://vercel.com/changelog/basetens-mammoth-1-and-elephant-1-now-available-on-ai-gateway-for-free)

## 内容

[Mammoth-1](https://vercel.com/ai-gateway/models/mammoth-1) and [Elephant-1](https://vercel.com/ai-gateway/models/elephant-1) from Baseten are now available for free on AI Gateway for one week. Free access is available through October 27. These decision models classify text, route requests, and score content against criteria you define.

Mammoth-1 is the larger, 27B model, while Elephant-1 is a smaller, 9B option. Mammoth-1 is #1 on the Jev Decision Index and Elephant-1 is tied for #1 on the Artificial Analysis Decision Index.

Both support a 16k-token context window and return choices, probabilities, and scores. Ask several questions about the same input in one request: select a support team with a Choice question, check for a refund request with a Boolean question, or rate urgency with a Score question. Your application chooses the probability threshold for acting automatically or sending a result for review.

Use `baseten/mammoth-1` or `baseten/elephant-1` as the model name:

See the [decision models documentation](https://vercel.com/docs/ai-gateway/modalities/decision) for question types and additional usage details.

AI Gateway provides a unified API for accessing models and tracking usage and cost. Decision calls appear in [logs](https://vercel.com/docs/ai-gateway/observability-and-spend/logs) and count toward [budgets](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets) alongside other model requests.

Browse [all decision models](https://vercel.com/ai-gateway/models?modality=decision) available on AI Gateway.

[Read more](https://vercel.com/changelog/basetens-mammoth-1-and-elephant-1-now-available-on-ai-gateway-for-free)
