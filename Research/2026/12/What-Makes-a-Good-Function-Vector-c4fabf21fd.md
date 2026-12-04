---
title: "What Makes a Good Function Vector?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05079"
tags: ["Function Vector", "任务表征", "头部选择"]
---

# What Makes a Good Function Vector?

提出内涵框架IF限制归因计算，改进function vector提取，转向量引导准确率平均提升18%。

[阅读原文](https://arxiv.org/abs/2606.05079)

## 内容

arXiv:2606.05079v2 Announce Type: replace
Abstract: Function vectors (FVs) are task representations elicited during in-context learning that can be used to steer Large Language Models. Yet there is little consensus on how FVs should be defined, and design choices in their construction remain poorly understood. We hypothesize that faithful task representations depend on the intensional frame (IF): the most salient subset of instruction tokens that is essential for task execution. We test this by comparing activation-based and gradient-based head selection for FV extraction. Restricting the computation of the attribution scores to the IF improves steering accuracy by $18\%$ on average, confirming that task-defining information is concentrated in a few tokens. Gradient-based attribution via Layer-wise Relevance Propagation recovers the better-performing FV at a $~500\times$ speedup, and injecting selected head outputs in a distributed manner considerably outperforms aggregating them into a single vector.
