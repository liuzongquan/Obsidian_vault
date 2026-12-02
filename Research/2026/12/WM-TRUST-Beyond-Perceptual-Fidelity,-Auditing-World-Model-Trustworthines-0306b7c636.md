---
title: "WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00270"
tags: ["WM-TRUST", "世界模型审计", "因果一致性"]
---

# WM-TRUST: Beyond Perceptual Fidelity, Auditing World Model Trustworthiness and Causal Consistency

提出WM-TRUST从八个维度审计世界模型可信度，并给出因果机制与输入去噪两类改进策略。

[阅读原文](https://arxiv.org/abs/2612.00270)

## 内容

arXiv:2612.00270v1 Announce Type: new
Abstract: Existing works attempting to evaluate world model trustworthiness chiefly do so from a robustness perspective. Furthermore, they are evaluated almost exclusively using performance-measures such as perceptual or consistency-based qualities. In this work, we introduce WM-TRUST to (1) systematically evaluate world model trustworthiness across eight dimensions: appearance fidelity, motion fidelity, robustness, privacy, hallucination, error propagation, fairness, and causality. Our audit spans high-stakes domains, surgery, driving and robotics, as well as simulated environments, covering both video-generative and causal world models (CWMs). We (2) propose measures to evaluate world model trustworthiness appropriate to its task and (3) further propose two strategies to improve world model trustworthiness. Our results show that causal mechanisms can improve prediction accuracy, adherence to environmental dynamics, and robustness in some settings, maintaining 93% two-step prediction accuracy in GridWorld under both clean and adversarial inputs, compared to below 30% for non-causal baselines under clean inputs and as low as 3.7% under attack. We further demonstrate that input denoising recovers 5.8 of the 8.9 object-recall points an encoder attack removes from a driving world model, and that steering its activations cuts low-motion videos from 14.7% to 0.7%. These findings highlight critical gaps between WM capabilities, deployment contexts, and evaluation practices, which can lead to misleading assessments of trustworthiness. Despite their promise, CWMs and mitigation strategies remain limited by the disentanglement of environmental factors in latent representations, motivating modular causal decompositions and localized latent-space interventions. Code and project page: https://github.com/yagmurtrkmn/WM-Trust and https://sudeonder.github.io/wm-trust/
