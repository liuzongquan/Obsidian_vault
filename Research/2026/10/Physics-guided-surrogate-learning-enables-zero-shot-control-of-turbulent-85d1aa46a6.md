---
title: "Physics-guided surrogate learning enables zero-shot control of turbulent wings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.09434"
tags: ["代理学习", "零样本控制", "湍流机翼"]
---

# Physics-guided surrogate learning enables zero-shot control of turbulent wings

提出物理引导代理学习，在湍流通道训练策略并零样本部署到NACA4412机翼，总阻力降低11.1%。

[阅读原文](https://arxiv.org/abs/2604.09434)

## 内容

arXiv:2604.09434v3 Announce Type: replace-cross
Abstract: Turbulent boundary layers over aerodynamic surfaces are a major source of aircraft drag, yet their control remains challenging due to multiscale dynamics and spatial variability, particularly under adverse pressure gradients. Reinforcement learning has outperformed state-of-the-art strategies in canonical flows, but its application to realistic geometries is limited by computational cost and transferability. Here we show that these limitations can be overcome by exploiting local structures of wall-bounded turbulence. Policies are trained in turbulent channel flows matched to wing boundary-layer statistics and deployed directly onto a NACA4412 wing section at $Re\_c=2\times10^5$ without additional training on the wing, constituting zero-shot deployment. The transferred policies reduce total drag by 11.1\%, while state-of-the-art opposition control reduces it by 8.9\%. With the actuation cost taken into account, the corresponding net-energy savings are 10.9\% and 8.8\%, respectively. Surrogate training provides an estimated improvement of four orders of magnitude in exploration efficiency over direct on-wing training, enabling scalable flow control.
