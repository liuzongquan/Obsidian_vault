---
title: "Thoughtful Prediction for Data-Efficient Pretraining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05253"
tags: ["TRIP", "数据高效预训练", "推理强化学习"]
---

# Thoughtful Prediction for Data-Efficient Pretraining

提出TRIP在预训练中交替推理RL与继续预训练，在8B参数下等效于多用3倍唯一token的标准继续预训练。

[阅读原文](https://arxiv.org/abs/2612.05253)

## 内容

arXiv:2612.05253v1 Announce Type: cross
Abstract: As the supply of compute has outpaced the growth of the human-written web, continued scaling of language model pretraining requires data-efficient algorithms that learn more from a corpus. The objective of compressing documents through next-token prediction has been highly successful, but makes each prediction with a fixed amount of computation. Prior works have considered applying reasoning reinforcement learning (RL) to pretraining as a data efficiency intervention, optimizing chain-of-thought to unroll challenging next-token predictions and hence learn more from a given document. However, these methods have required complex interventions to combat instability in text prediction rewards and have not outperformed standard continued pretraining (CPT) in compressing text. We introduce TRIP (Thoughtful ReInforcement Pretraining), which first warmstarts a text prediction reward model with CPT, teaching it to robustly condition on thoughts. This enables a simple, stable pretraining algorithm that alternates between reasoning RL and CPT using thoughts. In data-constrained CPT on a corpus of machine learning papers, TRIP matches standard CPT given $1.94\times$ more tokens. We observe favorable scaling along the axes of unique token count, parameter count, and optimization steps, matching standard CPT given $3\times$ more unique tokens at 8B parameters. Our results suggest a path to scaling data-constrained pretraining by directly optimizing reasoning for compression.
