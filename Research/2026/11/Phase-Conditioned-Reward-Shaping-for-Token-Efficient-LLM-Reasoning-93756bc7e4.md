---
title: "Phase-Conditioned Reward Shaping for Token-Efficient LLM Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11024"
tags: ["PCRS", "奖励塑形", "推理长度"]
---

# Phase-Conditioned Reward Shaping for Token-Efficient LLM Reasoning

提出阶段条件奖励塑形，平均回答长度降3.13%，Pass@16从86.08%升至87.67%。

[阅读原文](https://arxiv.org/abs/2611.11024)

## 内容

arXiv:2611.11024v1 Announce Type: cross
Abstract: Extended reasoning can help language models solve complex problems, but long responses often contain both useful computations and redundant checks. Conventional length penalties encourage shorter responses without distinguishing the functions of intermediate steps. We propose Phase-Conditioned Reward Shaping (PCRS), a framework that combines phase identification with training-time reward allocation. We investigate two classification routes: PCRS-H with a hidden-state classifier and PCRS-T with a frozen text classifier. Our main text classifier implementation assigns overlapping reasoning, execution, and revision labels to native chunks, then uses these labels and exact repetition to adjust existing token penalties. We compare the completed configurations on six mathematical and scientific reasoning benchmarks and examine four reward-weight settings with the text classifier. Compared with a baseline using token-level length penalties, the default text classifier configuration reduces mean response length by 3.13%; sampled Pass@1 is approximately 62.07% for both methods, while oracle Pass@16 rises from 86.08% to 87.67%. These results show how phase-informed penalty allocation can reduce output volume and improve multi-attempt coverage without inference-time classification.
