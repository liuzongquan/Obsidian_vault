---
title: "MIMORPHEUS: Rethinking Cross-Modal Supervision for Human Pose Estimation from Radar Signals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29341"
tags: ["MIMORPHEUS", "雷达姿态估计", "扩散生成"]
---

# MIMORPHEUS: Rethinking Cross-Modal Supervision for Human Pose Estimation from Radar Signals

用条件扩散由3D人体姿态生成雷达回波，数据增强使MPJPE降低6.8%-11.2%。

[阅读原文](https://arxiv.org/abs/2611.29341)

## 内容

arXiv:2611.29341v2 Announce Type: replace
Abstract: Deep learning has shown promise for estimating human pose with multiple-input multiple-output (MIMO) radar through walls. Building paired radar and pose datasets demands considerable time and manual effort, while large visual pose datasets provide no corresponding radar echoes. Physical simulation can supply synthetic signals, but requires expertise in scattering models and can leave a gap between simulated and real data. To address this challenge, we introduce MIMORPHEUS, a framework that generates radar echoes from 3D human poses through conditional diffusion. To prepare echo and pose representations, MIMO-VAE compresses the echoes according to their channel and fast time sample structure, while SkeleCoder learns pose features through contrastive alignment with echo features. These pose features then guide diffusion in the MIMO-VAE latent space, and the VAE decoder reconstructs echoes from the generated latents. Once trained, the generator augments radar data by producing different echoes for a recorded pose and supplies the radar modality for pose annotations in existing visual datasets. In data augmentation experiments, our method reduces MPJPE by 6.8%-11.2% across four radar pose estimators. Transfer experiments with three public pose datasets also show that visual pose annotations can supply useful radar training data. Code will be made publicly available on GitHub.
