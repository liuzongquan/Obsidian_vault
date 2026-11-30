---
title: "The Content-Geometry Tradeoff in World Models: When JEPA Learns Latent Maps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35007"
tags: ["SVReg", "世界模型", "JEPA"]
---

# The Content-Geometry Tradeoff in World Models: When JEPA Learns Latent Maps

提出切片方差正则SVReg与Slow SVReg，学习平滑潜在地图，在五项视觉控制任务困难设置下规划成功率最高。

[阅读原文](https://arxiv.org/abs/2611.35007)

## 内容

arXiv:2611.35007v1 Announce Type: cross
Abstract: A latent world model for planning needs two properties: latent distances that smoothly track progress toward a goal (geometry), and task-relevant factors that remain decodable from the latent representation (content). Common approaches prevent representation collapse with a stop-gradient (SG) target or a distributional regularizer, but we find that both often yield poor latent geometry. In this paper, we introduce sliced variance regularization (SVReg), which imposes a variance floor on latent projections along random directions. SVReg learns a smooth map of the agent's state. Its latent trajectories are smooth, and its latent distances track progress in navigation and reaching. These geometric benefits, however, can come with a tradeoff in content. SVReg can discard slowly changing, hard-to-predict factors, such as the pose of a manipulated object, that SG variants tend to preserve. To address this tradeoff, we propose Slow SVReg, which favors slowly changing factors with a slowness term and a gated residual predictor. It keeps these factors and improves planning. This simple recipe has the highest planning success in the hard settings of five visual control tasks, and it learns latent maps from first-person mazes and city walks.
