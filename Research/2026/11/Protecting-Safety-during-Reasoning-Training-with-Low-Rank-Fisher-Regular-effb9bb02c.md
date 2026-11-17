---
title: "Protecting Safety during Reasoning Training with Low-Rank Fisher Regularisation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20288"
tags: ["SP-EWC", "推理训练", "安全护栏"]
---

# Protecting Safety during Reasoning Training with Low-Rank Fisher Regularisation

提出子空间投影弹性权重固化SP-EWC，用低秩安全子空间约束推理微调，更好保持安全护栏且不过度拒答。

[阅读原文](https://arxiv.org/abs/2611.20288)

## 内容

arXiv:2611.20288v1 Announce Type: cross
Abstract: Large language models are trained to have safety guardrails, but these can be compromised while fine-tuning for new capabilities, such as reasoning. One way to mitigate this degradation is to modify the fine-tuning objective to preserve safety behaviour, but doing so effectively and efficiently remains challenging. We revisit Elastic Weight Consolidation (EWC), which penalises parameter updates based on sensitivity estimates from the diagonal of the Fisher information matrix (FIM). While EWC provides some protection, the diagonal approximation ignores interactions between parameters. We address this limitation by exploiting recent findings that safety-relevant behaviour is located in a low-rank subspace within models. Our method, Subspace-Projected Elastic Weight Consolidation (SP-EWC), projects gradients onto this subspace to capture non-diagonal curvature efficiently. We investigate three different ways of identifying the safety subspace: through safety fine-tuning updates (LoRA), safety-related activations (ActSVD), and contrastive representations of safety and utility data (cPCA). We find that this choice substantially affects performance, with SP-EWC using cPCA comparing favourably against existing methods by better maintaining safety guardrails without introducing excessive over-refusal.
