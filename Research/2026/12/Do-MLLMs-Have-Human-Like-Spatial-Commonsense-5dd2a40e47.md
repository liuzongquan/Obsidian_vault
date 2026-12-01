---
title: "Do MLLMs Have Human-Like Spatial Commonsense?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40964"
tags: ["SCRO-Bench", "空间常识", "遮挡推理"]
---

# Do MLLMs Have Human-Like Spatial Commonsense?

发布SCRO-Bench遮挡空间常识基准，8个MLLM显著低于人类且假阳性率更高。

[阅读原文](https://arxiv.org/abs/2611.40964)

## 内容

arXiv:2611.40964v1 Announce Type: new
Abstract: Spatial commonsense is an innate human ability that enables people to understand scene layouts and infer unseen content. Despite rapid advances in multimodal large language models (MLLMs), whether they possess human-like spatial commonsense remains an open question. To this end, we introduce SCRO-Bench (Spatial Commonsense Reasoning using Occlusion), a benchmark that uses occlusion to evaluate whether MLLMs possess spatial commonsense and the ability to leverage it in reasoning. The benchmark introduces occlusion into images of object clusters drawn from counting datasets, requiring models to apply spatial commonsense cues (e.g., cluster boundaries and layout completeness) to determine whether a specified occluded region covers at least one instance of the queried category. SCRO-Bench comprises 1,672 natural images, covering 120 object categories, along with two controlled synthetic test sets. We evaluate eight MLLMs and establish a human baseline, finding that the evaluated models perform substantially worse than humans and exhibit higher false positive rates than false negative rates overall. Further diagnostic and commonsense guidance experiments suggest that models possess some spatial commonsense but have yet to attain human-like competence, while explicit commonsense guidance can improve their performance. SCRO-Bench provides a foundation for evaluating and improving the capabilities of MLLMs that utilize spatial commonsense in reasoning. Project page: https://wuxianjingong123.github.io/scro-bench/
