---
title: "Structure Before Strength: Physics-Informed Reference Eikonal Learning for High-Frequency Radio Map Construction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37428"
tags: ["射线图", "PINN", "高频信道"]
---

# Structure Before Strength: Physics-Informed Reference Eikonal Learning for High-Frequency Radio Map Construction

提出参考程函函数刻画高频多径空间频率分布，用PINN两阶段学习辅助无线电地图构建，NMSE最低。

[阅读原文](https://arxiv.org/abs/2611.37428)

## 内容

arXiv:2611.37428v1 Announce Type: cross
Abstract: Accurate radio maps provide spatial channel knowledge for environment-aware wireless communications. However, their construction remains challenging in high-frequency multipath environments, where the underlying wave field exhibits rapid wavelength-scale spatial oscillations and complicated multipath interference. This paper proposes a propagation-structure-aware framework for received signal strength (RSS) radio-map construction. Based on high-frequency asymptotic analysis, we introduce a reference eikonal function that yields a direction-dependent redistribution of local spatial frequencies. We quantify the resulting branch-wise spatial frequency in terms of directional mismatch with the reference direction and identify an angular condition for spatial-frequency suppression. We further construct a computationally tractable surrogate reference eikonal that approximates the dominant propagation structure, and characterize its piecewise behavior in terms of smooth regions and critical regions. Building on this characterization, we develop a two-stage learning framework that first employs a physics-informed neural network (PINN) to estimate the reference eikonal under joint physics and data supervision, and subsequently exploits it as propagation-aware auxiliary information for RSS radio-map prediction. Experiments demonstrate that the proposed framework consistently achieves the lowest normalized mean squared error (NMSE) across diverse propagation settings, with consistent improvements across different backbones and enhanced training-data efficiency. The reference-eikonal construction is computationally efficient and yields accurate estimates that remain robust to moderate reference-direction mismatch, while ablation studies confirm the effectiveness of the proposed method.
