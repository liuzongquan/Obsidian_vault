---
title: "DepState-JEPA: Learning Depth-Grounded State Representation for Visual Perception and Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29246"
tags: ["DepState", "V-JEPA", "机器人操作"]
---

# DepState-JEPA: Learning Depth-Grounded State Representation for Visual Perception and Manipulation

DepState-JEPA用RGB-D双流联合嵌入预测架构，将深度几何与动作条件预测统一到共享潜状态。

[阅读原文](https://arxiv.org/abs/2610.29246)

## 内容

arXiv:2610.29246v2 Announce Type: replace-cross
Abstract: Predictive representations for robot manipulation should connect scene geometry with the state changes induced by actions. Our intuition is that understanding what an action will change starts with understanding where things are: complementary RGB and depth observations ground a common scene representation from which to infer those changes. Guided by this intuition, we introduce DepState-JEPA, a dual-stream RGB--Depth joint-embedding predictive architecture that connects spatial understanding with action-conditioned prediction through a shared latent state, DepState. Built on V-JEPA~2.1, the framework uses depth both as a complementary observation stream and to ground both modalities in metric 3D space, aggregating shared information into DepState while retaining modality-private features for decoding. Ray-conditioned readouts predict local features without target depth; after an action-conditioned transition, the same decoders predict future RGB and depth features using the predicted state and fixed initial private features. Robot-state readouts provide recursive proprioceptive inputs; object-trajectory supervision and calibrated forward kinematics shape state learning through motion targets and joint--TCP consistency. Comparisons show stronger RGB-encoder transfer after RGB-D adaptation, feature completion, conditioned visual forecasting, and manipulation success. Within-model ablations identify contributions from depth content, metric coordinates, and future-state matching, with additional control gains from FK regularization. The project page is available at https://shawnleung-sii.github.io/depstate-jepa/.
