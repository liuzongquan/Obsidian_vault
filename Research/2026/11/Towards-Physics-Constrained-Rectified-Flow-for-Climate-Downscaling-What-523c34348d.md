---
title: "Towards Physics-Constrained Rectified Flow for Climate Downscaling: What Projections Can Certify?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22283"
tags: ["PC-RF", "气候降尺度", "物理约束"]
---

# Towards Physics-Constrained Rectified Flow for Climate Downscaling: What Projections Can Certify?

论文评估物理约束整流流降尺度方法，发现非负性与质量守恒可由投影精确保证但感知指标无明显增益。

[阅读原文](https://arxiv.org/abs/2611.22283)

## 内容

arXiv:2611.22283v1 Announce Type: new
Abstract: Statistical downscaling restores the regional detail behind flooding and crop stress, but diffusion and flow-matching generators can produce sharp fields that break the conservation laws of their coarse input. Physics-Constrained Rectified Flow (PC-RF) is a conditional flow-matching downscaler. Its training penalties target wind divergence, negative precipitation, and mass drift from the coarse total, and a projection after sampling removes the last two exactly. On one corrupted synthetic field with no trained network, the projection drives the Non-negativity Violation Rate (NVR) from 0.236 and the Mass-Conservation Error (MCE) from 0.184 to zero, and the penalties lower the Divergence Error (DE) by about 30%. On ERA5 the projection gives PC-RF and RF-base, the penalty-free rectified-flow baseline, an NVR of exactly zero and an MCE of zero up to float32 rounding. The penalties add no perceptual gain that we can separate from training budget or run-to-run variation. At a matched budget on 2019-2021, PC-RF has no edge over RF-base (SSIM 0.939 vs. 0.942, PSNR 31.81 vs. 31.79, CRPS 0.771 vs. 0.772). Our unprojected CorrDiff reimplementation beats both flow models on PSNR (28.38) and CRPS (1.092) on 2020, yet 45% of its ensemble-mean precipitation cells are negative. On ERA5 a sign error in the divergence operator made that penalty and DE act on a deformation-like term. The fine reference is interpolated from ERA5 and accumulates precipitation over a longer window, so the perceptual scores cannot establish downscaling skill. NVR and MCE need one pass and no fine reference, so we argue they should run first as pass-or-fail checks, with DE as a diagnostic.
