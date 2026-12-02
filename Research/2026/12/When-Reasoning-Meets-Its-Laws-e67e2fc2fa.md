---
title: "When Reasoning Meets Its Laws"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.17901"
tags: ["LoRe", "推理定律", "LoRe-Bench"]
---

# When Reasoning Meets Its Laws

提出推理定律LoRe框架与LoRe-Bench，发现多数推理模型具单调性但缺乏可组合性。

[阅读原文](https://arxiv.org/abs/2512.17901)

## 内容

arXiv:2512.17901v2 Announce Type: replace
Abstract: Despite the superior performance of Large Reasoning Models (LRMs), their reasoning behaviors are often counterintuitive, e.g., excessive reasoning on simple questions or insufficient reasoning on complex ones, leading to suboptimal reasoning capabilities. To theoretically formalize the desired reasoning behaviors, this paper presents the Laws of Reasoning (LoRe), a unified framework that characterizes intrinsic reasoning patterns in LRMs. We first propose compute law with the hypothesis that the reasoning compute should scale linearly with question complexity. Beyond compute, we extend LoRe with a supplementary accuracy law, positing exponential decay of accuracy with increasing complexity. Since the question complexity is difficult to quantify in practice, we examine these hypotheses by two properties of the laws, monotonicity and compositionality. We therefore introduce LoRe-Bench, a benchmark that systematically measures these two tractable properties for large reasoning models. Evaluation shows that most reasoning models exhibit reasonable monotonicity but lack compositionality. In response, we develop an effective finetuning approach that enforces compute-law compositionality. Extensive empirical studies demonstrate that better compliance with compute laws yields consistently improved reasoning performance on multiple benchmarks, and uncover synergistic effects across properties and laws. Project page: https://lore-project.github.io/
