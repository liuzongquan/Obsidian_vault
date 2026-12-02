---
title: "A Physics-Informed EKF with Cross-Covariance Awareness for Underwater Navigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01340"
tags: ["扩展卡尔曼滤波", "水下导航", "交叉协方差"]
---

# A Physics-Informed EKF with Cross-Covariance Awareness for Underwater Navigation

提出显式建模过程与量测交叉协方差的物理信息EKF，在真实AUV轨迹上导航精度较基线提升34%。

[阅读原文](https://arxiv.org/abs/2612.01340)

## 内容

arXiv:2612.01340v1 Announce Type: cross
Abstract: Accurate underwater navigation is commonly performed using inertial sensors and a Doppler velocity log. Recently, a physics-informed inertial dead-reckoning approach offered an externally-derived inertial-based update to the navigation filter, creating a correlation between the measurement and process noise covariances. In this work, a physics-informed extended Kalman filter (EKF) with cross-covariance awareness framework is proposed for navigation of autonomous underwater vehicles (AUVs). Unlike conventional EKF that assumes independence between process and measurement errors, the proposed method explicitly incorporates the cross-covariance within the filter. This enables improved uncertainty modeling and more consistent state estimation in underwater environments. The framework is evaluated using real-world AUV trajectories. Experimental results demonstrate that the proposed cross-covariance-aware formulation consistently improves navigation accuracy. For unseen test data, the proposed method achieves an improvement of 34% over the baseline. The proposed framework provides a theoretically grounded and physically consistent solution for robust underwater inertial navigation.
