---
title: "AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04969"
tags: ["热红外超分", "作物水胁迫", "Jetson部署"]
---

# AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment

AgriTATSR用RGB引导的任务感知热红外超分服务作物水胁迫评估，温室数据F1达84.03%并可在Jetson Nano部署。

[阅读原文](https://arxiv.org/abs/2612.04969)

## 内容

arXiv:2612.04969v1 Announce Type: new
Abstract: Reliable crop water stress assessment requires physiologically meaningful thermal imagery, yet low-cost UAV-mounted sensors often produce low-resolution thermal observations that limit accurate Crop Water Stress Index (CWSI) estimation. To address this issue, we propose AgriTATSR, an RGB-guided task-aware thermal image super-resolution framework for agricultural water stress monitoring. AgriTATSR consists of an Attentive Structural Guidance Stream (ASGS), which extracts hierarchical high-frequency structural priors from high-resolution RGB images, and a Selective Physiological Gating Stream (SPGS), which progressively integrates these priors through Efficient Spatial Processing Groups (ESPGs). By combining multi-scale feature extraction, spatial gating, and efficient channel attention, ESPG selectively enhances physiologically meaningful thermal structures while preserving computational efficiency. Under multi-objective supervision, AgriTATSR jointly optimizes reconstruction fidelity and downstream CWSI-based drought classification performance. Experiments on a multi-species greenhouse dataset show that the proposed method achieves an F1-score of 84.03%, while maintaining competitive reconstruction quality and edge-deployment efficiency on an NVIDIA Jetson Nano 4GB.
