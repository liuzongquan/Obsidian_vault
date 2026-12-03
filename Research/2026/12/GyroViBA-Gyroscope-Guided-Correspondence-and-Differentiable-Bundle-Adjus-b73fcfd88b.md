---
title: "GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03749"
tags: ["GyroViBA", "视觉里程计", "陀螺仪"]
---

# GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry

提出陀螺仪引导的自监督视觉里程计，前端预测特征位置、后端可微BA，UZH-FPV上ATE降15.5%。

[阅读原文](https://arxiv.org/abs/2612.03749)

## 内容

arXiv:2612.03749v1 Announce Type: new
Abstract: Aggressive camera motion, particularly rapid rotation during exposure, can cause severe motion blur, degrading visual structures and feature correspondence. Since bundle adjustment (BA) relies on available visual observations, it cannot recover motion information lost in severely blurred images. To address this limitation, we propose GyroViBA, a gyroscope-guided self-supervised visual odometry (VO) framework that exploits complementary rotational information for both feature correspondence estimation and geometric learning. In the frontend, gyroscope-derived inter-frame rotations are projected onto the image plane to predict feature locations, which are refined through visual matching. Prediction residuals and propagated gyroscope uncertainty are further used to adapt the search radius, image pyramid, and patch size. In the backend, gyroscope-derived rotation constraints are jointly optimized with visual reprojection factors through differentiable BA, enabling geometric gradients to supervise feature learning without ground-truth poses or correspondence annotations. Extensive experiments on UZH-FPV and VCU-RVI Motion demonstrate the effectiveness of GyroViBA. Compared with the strongest baselines, it reduces average ATE and ARE by 15.5\% and 23.3\%, respectively, on UZH-FPV. On VCU-RVI Motion, it successfully processes all six sequences, reducing ATE and ARE by 39.2\% and 23.1\%, respectively, compared with KLT. Experiments on self-collected GoPro sequences further validate the complementary contributions of gyroscope-assisted correspondence prediction and rotation-constrained learning, particularly under high angular motion.
