---
title: "TamedFlow: Trajectory-Aware Distillation for Teacher-Assisted Diffusion Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26025"
tags: ["TamedFlow", "扩散蒸馏", "轨迹估计"]
---

# TamedFlow: Trajectory-Aware Distillation for Teacher-Assisted Diffusion Sampling

论文提出 TamedFlow 结合跨架构特征对齐与随机 rollout 监督缓解组合鸿沟，DiT-XL/2 蒸馏到 B/2 后 FID 2.58、相对 DDIM-50 加速 2.25 倍。

[阅读原文](https://arxiv.org/abs/2610.26025)

## 内容

arXiv:2610.26025v2 Announce Type: replace-cross
Abstract: Diffusion Transformers (DiTs) deliver high-fidelity image and video generation, but inference requires many sequential model evaluations. Two acceleration strategies are increasingly important: model compression makes each evaluation cheaper, while adaptive inference avoids selected teacher computation through reuse, forecasting, or speculative execution. Their combination, however, is brittle: directly applying the evaluated adaptive methods to a compressed student can degrade quality, an observed failure mode we call the \textbf{Combination Gap}. We link this gap to a mismatch between pointwise distillation and short-horizon execution: a student trained at teacher states need not remain reliable when its own predictions are chained. We propose \textbf{TamedFlow}, which trains a compressed DiT for this deployed role through cross-architecture feature alignment, a near-identity Velocity Alignment Head, and randomized rollout supervision. At inference, a lightweight Learnable Trajectory Estimator routes completed drafts: accepted drafts bypass the teacher, while rejected drafts roll back and receive one teacher rescue step. Distilling DiT-XL/2 into DiT-B/2, TamedFlow reaches FID $2.58$ at $2.25\times$ measured speedup over DDIM-50 on ImageNet $256\times256$. Ablations support trajectory supervision, and routing controls favor LTE over random decisions at nearly matched latency. Evaluations on ImageNet $512\times512$, MS-COCO, and Latte/FaceForensics extend the empirical scope.
