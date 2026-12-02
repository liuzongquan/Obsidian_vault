---
title: "Acquire, Preserve, or Abstain: Student-Aware Factual Knowledge Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00676"
tags: ["知识蒸馏", "事实保持", "ApaKD"]
---

# Acquire, Preserve, or Abstain: Student-Aware Factual Knowledge Distillation

提出ApaKD无标注框架，将样本路由至获取、保持或弃答，兼顾新知识获取与已有知识保持。

[阅读原文](https://arxiv.org/abs/2612.00676)

## 内容

arXiv:2612.00676v1 Announce Type: new
Abstract: Knowledge distillation transfers capabilities from large teachers to smaller students, but its impact on retained student knowledge remains underexplored. We formulate factual distillation as a joint acquisition--preservation problem and distinguish acquisition and preservation hallucination. A controlled study shows that correct targets absent from the initial student are harder to acquire and more disruptive, while conflicting incorrect targets induce interference and overwrite. We propose ApaKD, a gold-free framework that routes examples to acquisition, preservation, or abstention using teacher consistency, student stability, and disagreement. Across two teacher--student pairs and four factual QA benchmarks, ApaKD improves preservation while retaining selective acquisition.
