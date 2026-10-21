---
title: "Beyond a Single Direction: Chain-of-Thought Disrupts Simple Steering of Refusal"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.26772"
tags: ["CoT", "激活引导", "拒绝机制"]
---

# Beyond a Single Direction: Chain-of-Thought Disrupts Simple Steering of Refusal

发现推理模型拒绝行为由残差流与思维链共同编码，仅激活引导难逆转。

[阅读原文](https://arxiv.org/abs/2605.26772)

## 内容

arXiv:2605.26772v2 Announce Type: replace
Abstract: Large reasoning models (LRMs) generate chain-of-thought (CoT) traces before producing final outputs, introducing a dynamic internal state that may complicate control mechanisms such as refusal. Unlike instruction-tuned LLMs, where refusal is mediated by a single directional subspace, refusal in large reasoning models (LRMs) additionally depends on the CoT. In DeepSeek-R1-Distill-LLaMA-8B, activation steering reverses refusal in only 39% of cases when the CoT is kept fixed, but removing the CoT entirely increases this to 70%, indicating that the CoT actively reinforces refusal. In a two-stage intervention where the model regenerates its CoT under activation steering, refusal is reversed in 94% of cases, while the resulting CoT alone retains 48% of this effect even after steering is removed. This suggests that the CoT can carry and reconstruct the compliance signal independently. These findings indicate that refusal in LRMs is jointly encoded in residual stream activations and CoT. This joint activation makes LRM more robust against activation-level interventions alone, but exposes CoT to a possible alternative surface attack.
