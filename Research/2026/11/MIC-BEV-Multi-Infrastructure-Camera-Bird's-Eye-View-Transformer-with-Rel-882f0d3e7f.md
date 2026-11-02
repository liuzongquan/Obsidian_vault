---
title: "MIC-BEV: Multi-Infrastructure Camera Bird's-Eye-View Transformer with Relation-Aware Fusion for 3D Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.24688"
tags: ["MIC-BEV", "路侧感知", "BEV检测"]
---

# MIC-BEV: Multi-Infrastructure Camera Bird's-Eye-View Transformer with Relation-Aware Fusion for 3D Object Detection

提出支持异构多相机的路侧BEV Transformer MIC-BEV，并发布M2I合成数据集，提升3D检测与退化鲁棒性。

[阅读原文](https://arxiv.org/abs/2510.24688)

## 内容

arXiv:2510.24688v2 Announce Type: replace
Abstract: Infrastructure-based perception plays a crucial role in intelligent transportation systems by providing global situational awareness and enabling cooperative autonomy. However, camera-based 3D object detection remains challenging under multi-view infrastructure setups, heterogeneous camera configurations, degraded sensing conditions, diverse road layouts, and adverse environmental conditions. We introduce MIC-BEV, a Transformer-based bird's-eye-view (BEV) perception framework for infrastructure-based multi-camera 3D object detection. MIC-BEV supports a variable number of cameras with heterogeneous intrinsic and extrinsic parameters and uses a graph-enhanced fusion module to adaptively integrate multi-view image features by modeling geometric relationships between cameras and the BEV grid. To support training and evaluation, we introduce M2I, a synthetic dataset featuring diverse camera layouts, road geometries, environmental conditions, and sensor-degradation cases. Experiments on the simulated M2I dataset and the real-world RoScenes dataset show that MIC-BEV achieves strong 3D detection performance and improved robustness under challenging conditions. Ablation studies validate the effectiveness of its key design choices, while weight analyses show that the learned fusion weights are associated with view-reliability factors and adapt to degraded camera inputs. We further report computational cost and deployment-related factors, providing additional evidence of practical feasibility and real-world deployment potential. These results indicate that MIC-BEV is a promising framework for infrastructure-based perception. The dataset and source code are available at: https://github.com/HandsomeYun/MIC-BEV.
