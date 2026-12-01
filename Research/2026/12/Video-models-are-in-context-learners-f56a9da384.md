---
title: "Video models are in-context learners"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40122"
tags: ["视频模型", "上下文学习", "Gemini Omni"]
---

# Video models are in-context learners

首次证明Gemini Omni 1.1、Seedance 2.5等视频模型无需权重更新即具备少样本上下文学习能力。

[阅读原文](https://arxiv.org/abs/2611.40122)

## 内容

arXiv:2611.40122v1 Announce Type: cross
Abstract: The transition from zero-shot prompting to few-shot in-context learning was an important milestone in the rise of large language models as general-purpose foundation models. We show for the first time that off-the-shelf generative video models (Gemini Omni 1.1, Seedance 2.5) are in-context learners too, requiring no weight updates, adapters, or architectural changes. Our findings are threefold: (1) Video models can leverage in-context examples to beat zero-shot performance across a wide variety of spatiotemporal prompt formats. (2) Across many tested computer vision and reasoning tasks, error rates systematically decrease with more in-context examples. (3) On a controlled task, in-context learning and best-of-N sampling are super-additive: more examples in context make inference-time scaling increasingly effective. Our findings reveal a deep parallel between frontier language and video models: the ability to infer patterns from in-context examples. This convergence raises a broader question: does intelligence in generative models follow a common developmental path, irrespective of the modality?
