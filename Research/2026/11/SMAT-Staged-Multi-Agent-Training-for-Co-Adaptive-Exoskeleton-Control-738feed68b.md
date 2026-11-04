---
title: "SMAT: Staged Multi-Agent Training for Co-Adaptive Exoskeleton Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.07618"
tags: ["SMAT", "外骨骼控制", "肌肉骨骼仿真"]
---

# SMAT: Staged Multi-Agent Training for Co-Adaptive Exoskeleton Control

提出分阶段多智能体训练框架SMAT用于髋部外骨骼协同适应，仿真中髋部肌肉激活平均降低10.1%。

[阅读原文](https://arxiv.org/abs/2603.07618)

## 内容

arXiv:2603.07618v2 Announce Type: replace-cross
Abstract: Effective exoskeleton assistance requires co-adaptation: as the device alters joint dynamics, the user reorganizes neuromuscular coordination, creating a non-stationary learning problem. Most learning-based approaches do not explicitly account for the sequential nature of human motor adaptation, leading to training instability and poorly timed assistance. We propose Staged Multi-Agent Training (SMAT), a four-stage curriculum inspired by how users acclimate to a wearable device. In SMAT, a musculoskeletal human actor and a bilateral hip exoskeleton actor are trained progressively: the human first learns unassisted gait, then adapts to the added device mass; the exoskeleton subsequently learns a positive assistance pattern against a stabilized human policy, and finally both agents co-adapt with full torque capacity and bidirectional feedback. We implement SMAT in the MyoAssist simulation environment using a 26-muscle lower-limb model and an attached hip exoskeleton. Our musculoskeletal simulations demonstrate that the learned exoskeleton control policy produces an average 10.1% reduction in simulated hip muscle activation relative to the no-assist condition. We validated the learned controller in an offline setting using open-source gait data, then deployed it to a physical hip exoskeleton for treadmill experiments with five subjects. The resulting policy delivers consistent assistance and predominantly positive mechanical power without the need for any explicitly imposed timing shift (mean positive power: 13.6 W at 6 Nm RMS torque to 23.8 W at 9.3 Nm RMS torque, with minimal negative power) consistently across all subjects without subject-specific retraining.
