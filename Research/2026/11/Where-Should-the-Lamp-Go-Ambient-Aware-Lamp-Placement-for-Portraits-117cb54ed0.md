---
title: "Where Should the Lamp Go? Ambient-Aware Lamp Placement for Portraits"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22005"
tags: ["LightMatch", "布光", "人像"]
---

# Where Should the Lamp Go? Ambient-Aware Lamp Placement for Portraits

提出LightMatch逆布光框架，分离环境光并优化灯具位置，真实拍摄中灯位误差降低37.7%。

[阅读原文](https://arxiv.org/abs/2611.22005)

## 内容

arXiv:2611.22005v1 Announce Type: new
Abstract: Portraits shape first impressions, and lighting is an important factor. Prior work, such as lighting estimation and portrait relighting, edits lighting after capture but does not guide where to place a light before the shot. This leaves an open question: where should a light go to best light a face? Therefore, we propose LightMatch, a preference-grounded inverse lighting framework that disentangles the controllable light from ambient illumination and optimizes its placement. We first learn a Bradley-Terry quality model from pairwise human judgments. A perception head then regresses spherical-harmonic lighting from frozen self-supervised features via cross-attention. Finally, a placement solver isolates the light via spherical-harmonic linearity and optimizes its reachable position. On held-out environments, LightMatch attains 87.8% of the oracle improvement, outperforming the conventional solver that ignores ambient light by a relative 28.4% and the same pipeline with the widely used DPR estimator by a relative 70.5%. It reaches 73.2% on real OLAT faces of unseen identities and, on our real captures, cuts lamp-direction error by 37.7%.
