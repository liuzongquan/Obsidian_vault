---
title: "Weakly Convex Ridge Regularization for 3D Non-Cartesian MRI Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.27158"
tags: ["WCRR", "非笛卡尔MRI", "弱凸正则"]
---

# Weakly Convex Ridge Regularization for 3D Non-Cartesian MRI Reconstruction

训练旋转不变弱凸岭正则器用于3D非笛卡尔MRI重建，兼顾效率与鲁棒性。

[阅读原文](https://arxiv.org/abs/2603.27158)

## 内容

arXiv:2603.27158v3 Announce Type: replace
Abstract: While highly accelerated non-Cartesian acquisition protocols significantly reduce scan time, they often entail long reconstruction delays. Deep learning based reconstruction methods can alleviate this, but often lack stability and robustness to distribution shifts. As an alternative, we train a rotation invariant weakly convex ridge regularizer (WCRR). The resulting variational reconstruction approach is benchmarked against state of the art methods on retrospectively simulated data and (out of distribution) on prospective GoLF SPARKLING and CAIPIRINHA acquisitions. Our approach consistently outperforms widely used baselines and achieves performance comparable to Plug and Play reconstruction with a state of the art 3D DRUNet denoiser, while offering substantially improved computational efficiency and robustness to acquisition changes. In summary, WCRR unifies the strengths of principled variational methods and modern deep learning based approaches.
