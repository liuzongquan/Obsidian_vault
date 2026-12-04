---
title: "NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05398"
tags: ["NavBrain-VLN", "视觉语言导航", "R2R-CE"]
---

# NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation

提出NavBrain-VLN自演化与协同推理导航系统，R2R-CE未见场景成功率79.3%、协同推理达82.5%，真机30次试验成功26次。

[阅读原文](https://arxiv.org/abs/2612.05398)

## 内容

arXiv:2612.05398v1 Announce Type: cross
Abstract: NavBrain-VLN is a vision-language navigation system for continuous indoor environments. It combines Self-Evolving Learning during training with optional Collaborative Inference at decision time. The training process starts from difficulty-guided supervised learning, uses policy execution to identify and correct errors, and applies route-aware online reinforcement learning to emphasize unresolved physical choices. The system is trained on a multi-source corpus containing 970,209 instruction-conditioned decision samples from HM3D, MP3D, R2R, RxR, and ScaleVLN. At inference, the Navigation Policy acts by default and can request a frozen General-Purpose VLM to verify its cached proposal or provide a bounded correction of at most three high-level pixel-goal decisions. On R2R-CE val-unseen, the panoramic Navigation Policy reaches 79.3% success, and Collaborative Inference reaches 82.5%. On RxR-CE, the corresponding success rates are 83.8% and 87.7%. A separate physical-robot evaluation reports 26 successes in 30 trials (86.7%) for the single-front-view Navigation Policy running offline onboard after simulation-only training. This robot result does not include General-Purpose VLM assistance.
