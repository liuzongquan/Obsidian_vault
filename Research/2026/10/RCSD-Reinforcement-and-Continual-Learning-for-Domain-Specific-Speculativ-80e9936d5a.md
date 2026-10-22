---
title: "RCSD: Reinforcement and Continual Learning for Domain-Specific Speculative Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29527"
tags: ["RCSD", "推测解码", "持续学习"]
---

# RCSD: Reinforcement and Continual Learning for Domain-Specific Speculative Decoding

提出RCSD用推测解码中接受和拒绝序列构造隐式偏好对，提升平均接受长度和端到端速度。

[阅读原文](https://arxiv.org/abs/2610.29527)

## 内容

arXiv:2610.29527v1 Announce Type: new
Abstract: Speculative decoding accelerates large language model inference by employing a compact draft model to propose candidate tokens that are verified in parallel by a target model. Conventional training relies on soft-label distillation, which forces the draft model to mimic the target's full output distribution, including high-entropy regions that degrade acceptance rates and increase early rejection risk. We propose RCSD (Reinforcement and Continual Learning for Speculative Decoding), a training framework that aligns draft model optimization with the system-level objective of maximizing acceptance length. RCSD leverages naturally occurring accepted and rejected sequences during speculative inference to construct implicit preference pairs, with masked loss to avoid penalizing target-aligned tokens. Evaluated across multiple benchmarks, RCSD improves average acceptance length by 35% over HASS and achieves 1.35x faster end-to-end inference than HASS on practical workloads, without compromising generation quality.
