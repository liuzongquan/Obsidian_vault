---
title: "WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.39278"
tags: ["WorldFlow", "视频与3D运动预测", "世界模型"]
---

# WorldFlow: Joint Video and 3D Motion Prediction via Large-Scale Pretraining

提出联合预测视频与3D轨迹的世界模型，在144万样本上预训练，SpatialCog集ADE降低54.2%。

[阅读原文](https://arxiv.org/abs/2610.39278)

## 内容

arXiv:2610.39278v3 Announce Type: replace-cross
Abstract: Predicting future physical states stands as a central challenge in embodied intelligence. Existing video world models leave 3D dynamics implicit, action-based formulations remain tied to specific robot configurations, and 3D motion prediction models use flow-only supervision, providing a limited learning signal for physical dynamics. To circumvent these limitations, we introduce \method{}, a generative world model that jointly predicts future video and query-based 3D trajectories. By parameterizing 3D motion as continuous displacement tokens aligned with the video grid, a unified Mixture-of-Transformers (MoT) backbone jointly denoises both modalities under a rectified-flow objective. This formulation couples explicit geometric dynamics with visual evolution, effectively unlocking the physical commonsense embedded within pretrained video models. To empirically scale and validate this unified architecture, we train \method{} on a heterogeneous mixture of 1.44 million object-level samples spanning simulated and real-world domains. We further introduce WorldFlowBench, comprising 1,678 evaluation samples from 11 data sources across simulated and real-world interactions, including spatial reasoning tasks. Across all three evaluation sets, WorldFlow achieves the lowest average displacement error (ADE) and final displacement error (FDE) among the evaluated learning-based methods. Notably, on the challenging SpatialCog set, WorldFlow achieves an ADE of 0.060 m, a 54.2\% reduction compared with the strongest external baseline. It also reduces ADE and FDE by 55.9\% and 68.5\%, respectively, compared with its flow-only variant. Project page: https://roboscience-ai.github.io/worldflow-page/.
