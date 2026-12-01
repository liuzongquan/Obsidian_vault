---
title: "ExecHMR: Transition-Aware Recovery of Robot-Executable Human Motion with Bidirectional Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38651"
tags: ["ExecHMR", "人体动作恢复", "人形机器人"]
---

# ExecHMR: Transition-Aware Recovery of Robot-Executable Human Motion with Bidirectional Alignment

ExecHMR联合学习人体动作恢复与机器人动作预测，执行成功率86.0%，优于GENMO与FlowHMR。

[阅读原文](https://arxiv.org/abs/2611.38651)

## 内容

arXiv:2611.38651v1 Announce Type: cross
Abstract: Human motion recovery (HMR) from monocular video enables humanoid robot imitation, yet existing methods prioritize pose accuracy without explicitly modeling the transition dynamics required for reliable robot execution. Recent post-hoc fine-tuning with simulation-based tracking feedback treats recovery fidelity and executability as separate objectives, although human motion and robot action describe the same underlying aligned movement. We introduce ExecHMR, which jointly models human motion recovery and robot action prediction in a single training stage through inter-frame transition reasoning. ExecHMR uses a shared temporal Transformer with human reconstruction and temporal action branches, learning inter-frame transition dynamics for reliable execution from controller commands recorded in closed-loop simulation. To unify the two branches around this shared movement, bidirectional kinematic alignment matches label-relative residuals in a common kinematic space and alternates teacher roles, enabling mutual guidance while preserving single-pass inference. On test videos from 3DPW, EMDB and RICH, ExecHMR achieves 86.0% execution success, compared with 79.7% for GENMO and 76.3% for FlowHMR, leading all six baselines with the largest gains on fast motions. It also achieves the lowest camera-space errors on 3DPW and EMDB-1 among compared methods, and we demonstrate deployment on a physical humanoid.
