---
title: "Foresight Forcing: Learning Spatial Foresight for Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30963"
tags: ["空间预见", "3D特征监督", "95.01%成功率"]
---

# Foresight Forcing: Learning Spatial Foresight for Robotic Manipulation

提出Foresight Forcing，用冻结3D基础模型的patch特征差监督空间转移查询，RoboTwin2.0平均成功率95.01%。

[阅读原文](https://arxiv.org/abs/2611.30963)

## 内容

arXiv:2611.30963v1 Announce Type: cross
Abstract: Robotic manipulation policies can improve action prediction by anticipating how objects move and how their spatial relationships change. World Action Models (WAMs) learn to predict future visual observations, but their training objectives typically leave the underlying 3D geometric transitions implicit. To alleviate this problem, we introduce Foresight Forcing ($\mathcal{F}^{2}$), a WAM that learns a spatial transition representation from changes in a pretrained 3D feature space. During training, a frozen 3D foundation model extracts patch-wise feature differences from aligned current and future observations that provide dense supervision for geometry-aware feature transitions. We distill these targets into spatial transition queries, which are progressively refined from the current observation, language instruction, and proprioceptive state, and use them alongside current visual features to generate actions. At deployment, the policy predicts the queries without future observations or the 3D teacher. Experiments on LIBERO, LIBERO-Plus, and RoboTwin2.0 demonstrate strong manipulation performance and improved robustness, including 95.01% average success on RoboTwin2.0 Full. On six real-world manipulation tasks, $\mathcal{F}^{2}$ achieves a mean task score of 85.8%.
