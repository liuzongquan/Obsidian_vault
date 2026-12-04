---
title: "IRPO: Boosting Image Restoration via Post-training GRPO"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.00814"
tags: ["IRPO", "GRPO后训练", "图像复原"]
---

# IRPO: Boosting Image Restoration via Post-training GRPO

提出基于GRPO的图像复原后训练框架IRPO，选取预训练表现最差30%样本并组合通用、专家与复原三类奖励，域内提升0.93dB、OOD提升3.43dB。

[阅读原文](https://arxiv.org/abs/2512.00814)

## 内容

arXiv:2512.00814v4 Announce Type: replace
Abstract: Post-training has become effective for high-level generation, but its role in low-level vision remains underexplored. Existing image restoration methods often rely on fixed pixel-wise fitting to ground-truth images, which can lead to over-smoothing and weak generalization. We propose IRPO, a GRPO-based post-training framework for deterministic restoration models. IRPO is built around two axes: data formulation and reward modeling. For data formulation, we select the 30% underperforming samples from the pre-training stage, which improves both accuracy and training efficiency. For reward modeling, we combine fidelity-oriented and quality-aware feedback with three components: a General Reward for structural fidelity, an Expert Reward that uses a Vision-Language Model as a coarse visual-quality judge, and a Restoration Reward for task-specific low-level cues. Experiments on six in-domain and five out-of-domain (OOD) benchmarks show that IRPO improves the AdaIR baseline by 0.93 dB on in-domain tasks and 3.43 dB on OOD settings. Our code can be shown in https://github.com/HaoxuanXU1024/IRPO.
