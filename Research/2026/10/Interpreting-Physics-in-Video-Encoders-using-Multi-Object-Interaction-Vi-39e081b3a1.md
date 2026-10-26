---
title: "Interpreting Physics in Video Encoders using Multi-Object Interaction Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31983"
tags: ["V-JEPA2", "VideoMAE", "关系物理探测"]
---

# Interpreting Physics in Video Encoders using Multi-Object Interaction Videos

探测V-JEPA2与VideoMAE潜空间中的关系物理属性，发现仅部分物理量可跨环境与几何迁移。

[阅读原文](https://arxiv.org/abs/2610.31983)

## 内容

arXiv:2610.31983v1 Announce Type: new
Abstract: Video encoder models are increasingly used as world models for physical AI, where a policy plans by rolling out the latent, so what physics the latent holds bounds what the agent can plan over. Moreover, existing interpretability work probes quantities belonging to a single object; the quantities that make physics relational, such as momentum transfer, restitution, and friction, are defined between bodies and have not been examined. We probe relational physics attributes in two frozen self-supervised video encoders (V-JEPA2 and VideoMAE) under two-body settings and test if they transfer across environments. Our early findings are mixed. Both encoders separate elastic from inelastic collisions reliably. V-JEPA2's own predictor is less likely to predict a collision that creates kinetic energy compared to one that loses it. Momentum-violation detection appears in only one of the two encoders, a kinetic-energy readout survives a change of environment for V-JEPA2 but not for VideoMAE, and neither model holds a friction coefficient that survives a change of geometry.
