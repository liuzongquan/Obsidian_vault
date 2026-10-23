---
title: "What Makes a Good Unmasking Policy? A Controlled Study of Learned Unmasking in Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31576"
tags: ["扩散语言模型", "解掩码策略", "LLaDA-8B"]
---

# What Makes a Good Unmasking Policy? A Controlled Study of Learned Unmasking in Diffusion Language Models

系统研究扩散语言模型的学得解掩码策略，用轨迹收缩目标训练的856K参数策略在GSM8K上取得最佳精度-NFE前沿。

[阅读原文](https://arxiv.org/abs/2610.31576)

## 内容

arXiv:2610.31576v1 Announce Type: new
Abstract: Masked diffusion language models generate tokens in parallel, but their efficiency depends on which predictions are committed. Learned unmasking policies improve the speed--accuracy trade-off, yet differ in supervision, inputs, and capacity, obscuring which choices matter. We view supervised policies as distilling a decoding procedure through a teacher and examine independently what the teacher labels as committable, on which states the policy imitates it, what the policy observes, and how much the number of function evaluations (NFE) must decrease to offset policy overhead. We find that labeling predictions matching the final output is overly permissive at low NFE, and hidden states are weak alone but can complement confidence. About a 10% NFE reduction suffices to offset policy overhead for policies up to 7.5M parameters across tested settings. We therefore train a policy on trajectory-contraction targets, which accept only commitments staying on a reference trajectory, using confidence and hidden states. On LLaDA-8B-Instruct, the resulting 856K-parameter policy achieves the best accuracy--NFE frontier and highest throughput on GSM8K, is competitive at moderate targets on MATH-500 and HumanEval, and largely transfers to Dream-7B-Instruct.
