---
title: "One Evaluation Is Enough: Inversion-Free Image Editing with Trajectory Correction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.30827"
tags: ["ECT", "免反演编辑", "单步编辑"]
---

# One Evaluation Is Enough: Inversion-Free Image Editing with Trajectory Correction

提出ECT端点校准传输，仅用一次噪声评估与一次潜变量更新即可免反演完成真实图像编辑。

[阅读原文](https://arxiv.org/abs/2610.30827)

## 内容

arXiv:2610.30827v2 Announce Type: replace-cross
Abstract: Real-image editing commonly relies on inversion and iterative sampling, while efficient one-step editors often stabilize a large update by estimating and averaging editing fields at multiple noise levels. We ask a stricter question: is a single temporal field evaluation sufficient for reliable inversion-free editing? Our answer rests on a previously underused duality in a variance-preserving (VP) one-step model: one source-target query at a shared noisy state simultaneously determines a local angular semantic tangent and a clean endpoint displacement. We integrate the tangent over the analytically known remaining VP angle to obtain a nominal one-step transport, and use the endpoint displacement to correct its long-horizon extrapolation through a constrained projection. This transport-first, correction-second construction yields Endpoint-Calibrated Transport (ECT), a closed-form, training-free editor requiring only one noise level, two text conditions packed into one denoiser batch, and one latent update. ECT requires no image inversion, trajectory integration, second temporal observation, or iterative optimization, and can be directly applied to pretrained epsilon-prediction VP one-step generators. Across the reported benchmark settings, ECT delivers stable gains in editing quality within an extremely short editing time.
