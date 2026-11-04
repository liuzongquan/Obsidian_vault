---
title: "Diffusion models for eye-gaze trajectory generation using position and velocity representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.05522"
tags: ["眼动轨迹", "扩散模型", "位置速度表示"]
---

# Diffusion models for eye-gaze trajectory generation using position and velocity representations

用扩散模型生成眼动轨迹并比较位置与速度表示，位置模型八个特征的平均JS散度为0.016。

[阅读原文](https://arxiv.org/abs/2609.05522)

## 内容

arXiv:2609.05522v2 Announce Type: replace-cross
Abstract: Eye-tracking data are expensive to collect, requiring specialized hardware and controlled laboratory conditions, and difficult to share due to privacy regulations, which together limit the quantity and diversity of gaze data available for research. We investigate unconditional gaze generation using diffusion models in position and component-wise velocity representations. The models are trained and evaluated on eight-second visual-search trajectories from 28 participants, using a split of 23 training participants and five held-out validation participants, with three training seeds. Evaluation includes kinematic distributions, trajectory geometry, event statistics, and a temporal Wasserstein GAN with gradient penalty as a learned comparator. Across eight position-derived features, mean Jensen-Shannon divergence is $0.016 \pm 0.004$ for the position model and $0.037 \pm 0.002$ for the velocity model, with standard deviations calculated across training seeds. These scores do not establish that representation choice caused the difference. A separate comparison using the same evaluation method shows that the ordering of the models varies across training seeds. The position model also produces smaller feature discrepancies than a kinematic Markov baseline. Differences in saccade counts between real and generated data depend strongly on the velocity threshold used to detect events. The results provide quantitative reference measurements for unconditional gaze generation on this visual-search task and show how evaluation choices affect conclusions about generated gaze.
