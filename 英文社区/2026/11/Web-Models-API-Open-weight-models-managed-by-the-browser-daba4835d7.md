---
title: "Web Models API: Open-weight models managed by the browser"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-05T07:09:21+08:00"
link: "https://discuss.huggingface.co/t/web-models-api-open-weight-models-managed-by-the-browser/191445"
tags: ["Web Models", "浏览器推理", "开源权重"]
---

# Web Models API: Open-weight models managed by the browser

提出Web Models API，让网站在用户设备上请求并运行指定开源权重模型，由浏览器管理下载与执行

[阅读原文](https://discuss.huggingface.co/t/web-models-api-open-weight-models-managed-by-the-browser/191445)

## 内容

I’ve been working on the Web Models API, a proposal that lets websites request specific open-weight models and run them on the user’s device. The browser manages the model download, storage and execution, while users control which sites can access each model.

The goal is to give developers a way to use the models they’ve built and tested against without managing the inference runtime in their application. Model resources can be shared across sites, and prompts don’t need to be sent to an AI provider.

The proposal uses a registry of supported models, with model IDs tied to specific releases. If a requested model isn’t supported, the request fails rather than silently substituting another. The API covers generation, streaming, embeddings and sessions.

I’ve built an early implementation in Common, a Chromium-based browser currently in private alpha. The explainer and API reference are open for review; the browser implementation isn’t public yet.

I’d be interested in feedback from people building models and applications:

* Which models and tasks would you want supported?
* What would a model ID need to guarantee across browsers, especially for quantization and embeddings?
* What challenges do you see with a shared model registry?

[Explainer and API reference](https://github.com/kenzic/web-models-api-explainer)

[Proposal discussion](https://github.com/webmachinelearning/proposals/issues/22)

2 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/web-models-api-open-weight-models-managed-by-the-browser/191445)
