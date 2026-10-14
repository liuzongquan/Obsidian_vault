---
title: "Not All Drift Is a Mechanism: Tracing Prompt Adaptation in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18412"
tags: ["提示适配", "表征漂移", "MoE路由"]
---

# Not All Drift Is a Mechanism: Tracing Prompt Adaptation in LLMs

分析离散提示优化、prompt tuning与prefix tuning如何改变稠密与MoE模型的计算，指出适配位置决定任务信息传递路径，MoE中专家路由模式也不同。

[阅读原文](https://arxiv.org/abs/2610.18412)

## 内容

arXiv:2610.18412v1 Announce Type: cross
Abstract: Prompt-based adaptation offers several ways to specialize a frozen language model, ranging from natural-language prompt optimization to learned continuous prompts. These methods are usually compared through downstream performance, although similar outputs need not arise from similar internal computations. We study how discrete prompt optimization, prompt tuning, and prefix tuning alter the processing of dense and mixture-of-experts language models. Our analysis shows that the location of the adaptation predicts how task information is carried to the output: optimized text primarily changes response construction, input-level prompts write their influence into content representations, and layer-wise prefixes maintain direct control through attention. In MoE models, these differences further induce distinct expert-routing patterns. At the same time, common representation-level measurements respond strongly to generic context changes and do not reliably distinguish useful adaptations from matched placebos. We argue that understanding prompt adaptation requires separating representation drift from the part of that drift that is aligned with, and causally used by, the model's task computation. This perspective provides practical guidance for selecting, evaluating, and interpreting prompt adaptation methods.
