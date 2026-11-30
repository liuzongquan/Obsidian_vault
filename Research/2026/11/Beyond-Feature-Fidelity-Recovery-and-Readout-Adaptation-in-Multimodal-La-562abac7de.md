---
title: "Beyond Feature Fidelity: Recovery and Readout Adaptation in Multimodal Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36966"
tags: ["特征恢复", "读出适配", "多模态LLM"]
---

# Beyond Feature Fidelity: Recovery and Readout Adaptation in Multimodal Large Language Models

控制实验区分特征恢复与读出适配，发现直接适配原始特征常与恢复后适配相当，需分开评估。

[阅读原文](https://arxiv.org/abs/2611.36966)

## 内容

arXiv:2611.36966v1 Announce Type: new
Abstract: Feature recovery targets the geometry of a clean visual representation; multimodal prediction depends on how a readout uses that representation. We examine this distinction in controlled systems connecting a shared visual encoder to frozen language-side models through learned readouts. Across four downstream models and nine benchmarks, recovery has mixed effects under a clean-trained readout. Readout adaptation improves the reported utility in most evaluated model--benchmark combinations, yet adapting directly to raw features is often competitive with or better than adapting after explicit recovery. In a GQA control, additional readout training on recovered clean features raises the score from 58.82 to 59.35, while adaptation using recovered clean and corrupted features reaches 59.67. This limits attribution of the entire adaptation gain to distribution matching. Separate fidelity analyses characterize task-specific and task-agnostic recovery settings. Together, the results motivate evaluating the representation--readout pair through distinct measurements of feature fidelity, fixed-readout utility, and adapted-readout utility.
