---
title: "Refine Connections, Close the Gap: A Reliable Enhancement Framework for Driving Scene Topology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11058"
tags: ["TopoEnhance", "车道拓扑", "OpenLane-V2"]
---

# Refine Connections, Close the Gap: A Reliable Enhancement Framework for Driving Scene Topology

将驾驶场景拓扑增强建模为去噪式图重建，无需上游预测即可提升OpenLane-V2拓扑指标。

[阅读原文](https://arxiv.org/abs/2610.11058)

## 内容

arXiv:2610.11058v3 Announce Type: replace
Abstract: In autonomous driving, understanding scene topology -- the connectivity between lanes and traffic elements -- is critical for safe path planning and motion control. While current methods excel at detecting individual map elements, their connectivity reasoning often falls short of its theoretical potential, leaving a significant performance gap relative to the theoretical upper-bound (Oracle) achievable given the underlying detections. To bridge this gap, we propose TopoEnhance, a novel topology enhancement framework designed to unlock the latent potential of existing methods by refining their connectivity predictions. We formulate topology enhancement as a denoising-based reconstruction process, where the model learns to recover structural consistency from stochastically corrupted ground-truth graphs. This training strategy does not require predictions from upstream topology models. Experiments on OpenLane-V2 show that TopoEnhance consistently improves $TOP\_{ll}$ and $TOP\_{lt}$ across diverse prediction sources, narrowing the gap to the detection-conditioned Upper-Bound without source-specific retraining. Further evaluations demonstrate improvements in ego-route recoverability, downstream trajectory prediction, and temporal consistency.
