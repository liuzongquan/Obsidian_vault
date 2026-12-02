---
title: "Progress-JEPA: Plan-Aware Representation Learning for Latent World Model Predictive Control"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25337"
tags: ["JEPA", "世界模型", "模型预测控制"]
---

# Progress-JEPA: Plan-Aware Representation Learning for Latent World Model Predictive Control

提出Progress-JEPA从无奖励轨迹挖掘时间进度成本，Two-Room成功率100%并提升Push-T等任务。

[阅读原文](https://arxiv.org/abs/2607.25337)

## 内容

arXiv:2607.25337v4 Announce Type: replace
Abstract: Joint-Embedding Predictive Architectures (JEPAs) learn world models by predicting in representation space rather than reconstructing pixels, making them a natural backbone for latent model predictive control from offline demonstration logs. JEPA-style training optimizes short-horizon latent prediction, whereas planning requires a multi-step ranking of imagined futures by goal progress. Prior JEPA planners often inherit that ranking from embedding geometry, typically latent Euclidean distance, which arises as a byproduct of representation learning rather than as a progress cost mined from the logs. We propose Progress-JEPA, which retains the LeWM encoder-predictor backbone and mines a directed temporal cost from reward-free trajectories: same-trajectory step order supplies positive targets, cross-trajectory pairs act as heuristic negatives, and a rollout-consistency term matches the planner horizon. The mined supervision serves two roles: as the deployed planning cost when progress is topological, and as a representation signal that improves Euclidean planning when contact geometry dominates. Under locked evaluation, deploying the mined cost raises Two-Room success to 100.0% versus LeWM's 97.4%, while shared Euclidean planning on the same temporally trained checkpoint raises OGB-Cube by 14.2 points over LeWM and improves Push-T. Against LeWM and the concurrent RC-aux baseline under locked evaluation, Progress-JEPA matches or exceeds both methods on every environment. Ablations show that the directed head, cross-trajectory negatives, and rollout consistency each contribute. Progress-JEPA narrows the train-plan gap for JEPA world-model planners by discovering temporal progress structure in offline logs and co-designing cost form with plan-time deployment. Code is available at https://github.com/HKBU-KnowComp/Progress-JEPA.
