---
title: "Mechanistic Interpretability for End-to-End Self-Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41185"
tags: ["机制可解释", "端到端驾驶", "稀疏自编码"]
---

# Mechanistic Interpretability for End-to-End Self-Driving

用稀疏自编码器分析端到端驾驶模型激活，发现路线意图、车速和刹车等可解释特征并可调控输出。

[阅读原文](https://arxiv.org/abs/2610.41185)

## 内容

arXiv:2610.41185v1 Announce Type: cross
Abstract: End-to-end (E2E) autonomous driving models achieve strong planning performance but remain largely opaque, limiting observability and trust. We apply mechanistic interpretability to E2E driving by training Sparse Autoencoders (SAEs) on the internal activations of a simple, single-camera end-to-end path planning model. Unsupervised clustering of SAE latents reveals interpretable structure aligned with route intent, vehicle speed, and braking behavior, recovering route intent with 98.3% accuracy without supervision. Through paired counterfactual image edits, we further show that specific SAE features are visually grounded and systematically respond to scene changes such as traffic light state and stop sign presence. Steering individual SAE latents produces predictable, monotonic changes in planner outputs including lateral displacement, curvature, and braking. Finally, we demonstrate a practical application of these representations: we build a lightweight adapter trained on SAE latents that reduces trajectory selection error by 3.44%, outperforming an equivalent adapter that omits SAE latents, confirming that the sparse representation captures useful information for interpretability. Code and visualizations are available at https://mgagvani.github.io/mechanistic-interpretability-for-e2e-driving/
