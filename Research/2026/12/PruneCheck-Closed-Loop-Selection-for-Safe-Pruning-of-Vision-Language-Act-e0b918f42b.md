---
title: "PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40453"
tags: ["PruneCheck", "VLA剪枝", "闭环消融"]
---

# PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies

提出PruneCheck，用闭环配对消融选择VLA保留组件，8个检查点均保持任务成功率。

[阅读原文](https://arxiv.org/abs/2611.40453)

## 内容

arXiv:2611.40453v1 Announce Type: new
Abstract: Vision-language-action (VLA) policies achieve strong results in robot manipulation. Their size makes deployment on robot hardware costly, so they are pruned. Current methods select the components to remove with importance scores borrowed from language-model pruning. These scores are computed without running the policy. They can select components that the closed-loop policy cannot run without. One aggregate success rate does not reveal this error. We propose PruneCheck, a closed-loop pruning framework that selects the components to keep by paired ablation instead of by score. Cheap scores only rank the candidates. Exact paired tests on identical initial states, registered in advance, decide which candidate is kept. On eight public VLA-Adapter checkpoints, PruneCheck reduces 24 gated fusion connections to one while preserving task success on all eight. The learned gate selects a sufficient connection on five checkpoints. Block Influence, the score of ShortGPT and EfficientVLA, does so on two. Its choices reduce success from 100% to 0% on one task suite. On the shipped checkpoint, the pruned policy reaches 91.8% success against 93.0% over 500 episodes. PruneCheck costs 6 to 9 GPU-hours per checkpoint on one GPU.
