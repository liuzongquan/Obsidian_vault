---
title: "Designing Versatile Samples for Learned Trajectory Scoring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.01799"
tags: ["轨迹评分", "端到端驾驶", "NAVSIM"]
---

# Designing Versatile Samples for Learned Trajectory Scoring

设计沿横向与纵向扰动人驾轨迹的样本构造方法，为冻结规划器提供更有效监督，NAVSIM上EPDMS提升0.3-0.4。

[阅读原文](https://arxiv.org/abs/2609.01799)

## 内容

arXiv:2609.01799v2 Announce Type: replace-cross
Abstract: Many current end-to-end driving policies emit a pool of candidate trajectories and select one, which makes selection a separable component: a scorer can be retrained while the planner, its backbone, and its trajectory generator all stay frozen. However, many strong planners concentrate their proposals around safe mode, providing limited supervision near decision boundaries. In this work, we design a training dataset that provides more informative supervision for the scorer. In particular, we construct two generators that perturb the logged human trajectory along the two axes a vehicle can be displaced: laterally toward the drivable boundary and longitudinally toward a leading vehicle. The designed dataset produces more informative positive and negative samples than the base planner's proposal pool. We attach a transformer-based scorer to two frozen generative planners, DiffusionDrive and MeanFuser, and train it on the NAVSIM navtrain dataset. The results of the experiments show that we achieve 90.1 EPDMS on DiffusionDrive and 90.4 EPDMS on MeanFuser when using ResNet-34, with 0.4 and 0.3 EPDMS respectively, from the designed training dataset. The code is publicly available at https://github.com/PurdueDigitalTwin/Versatile-Scoring.
