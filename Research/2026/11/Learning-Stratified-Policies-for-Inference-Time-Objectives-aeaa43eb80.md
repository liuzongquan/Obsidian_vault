---
title: "Learning Stratified Policies for Inference-Time Objectives"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23154"
tags: ["LoRA策略群", "pass@k", "推理采样"]
---

# Learning Stratified Policies for Inference-Time Objectives

提出分层策略，将推理时k个样本分配给多个LoRA策略，提升pass@k表现。

[阅读原文](https://arxiv.org/abs/2611.23154)

## 内容

arXiv:2611.23154v1 Announce Type: cross
Abstract: Inference-time scaling improves the performance of large language models by sampling multiple responses and evaluating their collective utility. However, many existing approaches obtain these samples by repeatedly sampling from a single policy. In this work, we study if the sample budget at inference time can instead be allocated across a population of policies. We introduce stratified policies, where each of $k$ learned policies contributes one response to a $k$-sample inference-time objective. We realize this policy population using separate LoRA adapters on a shared language model backbone and optimize it for pass@$k$. We theoretically motivate the approach by analyzing the linear setting; a population of LoRAs can achieve zero best-of-$k$ approximation error in settings where every single LoRA has strictly positive prediction error. Empirically, we demonstrate that stratified policies consistently improve pass@$k$ over a single-policy baseline across multiple reasoning tasks. Overall, our results highlight how distributing samples across complementary policies can be a more effective use of sample budget than repeated i.i.d. sampling from a single policy at inference time.
