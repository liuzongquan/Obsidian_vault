---
title: "ECHO: Efficient Causal Self-Recursion Beyond Auxiliary Multi-Token Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24766"
tags: ["ECHO", "多token预测", "动态深度采样"]
---

# ECHO: Efficient Causal Self-Recursion Beyond Auxiliary Multi-Token Prediction

提出ECHO让主干末层预测多horizon，配合动态深度采样，以一半MTP开销提升推理与代码表现。

[阅读原文](https://arxiv.org/abs/2610.24766)

## 内容

arXiv:2610.24766v1 Announce Type: new
Abstract: Existing Multi-token prediction (MTP) methods are auxiliary by design: the multi-horizon loss mostly trains modules attached to the backbone, and each added horizon costs another module and another pass. We propose Efficient Causal Self-Recursion (ECHO), which removes both costs. The backbone's own final layer predicts every horizon, so the supervision lands on the parameters that generate the next token, and Dynamic Depth Sampling (DDS) keeps deeper horizons affordable by drawing the training depth with probabilities that decay along depth. Future prediction thus becomes part of the autoregressive objective rather than a task attached to it, and the gains follow on both sides of it. In pretraining, added depth converts into downstream accuracy where auxiliary modules saturate, concentrating on reasoning and code at half the MTP training overhead of training every depth. At inference, the pretrained model is its own drafter: it drafts beyond the depth it was trained for, and keeps its draft-target alignment on the open-ended, high-entropy generation where post-hoc drafters lose theirs. The advantage survives a doubled token budget, a repeated pretraining run, and supervised finetuning.
