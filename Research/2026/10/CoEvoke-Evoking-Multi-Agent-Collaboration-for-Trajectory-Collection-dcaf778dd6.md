---
title: "CoEvoke: Evoking Multi-Agent Collaboration for Trajectory Collection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14021"
tags: ["CoEvoke", "多智能体协作", "轨迹收集"]
---

# CoEvoke: Evoking Multi-Agent Collaboration for Trajectory Collection

提出CoEvoke跨域框架，通过受控扰动与受限参考引导收集4567条可重建轨迹，使ACPBench-Hard成功率从35.38%升至42.12%，SWE验证器训练提升7.60-9.40分。

[阅读原文](https://arxiv.org/abs/2610.14021)

## 内容

arXiv:2610.14021v1 Announce Type: cross
Abstract: Training multi-agent collaboration requires trajectories of checking, feedback, and repair, yet task-solving rollouts may end in immediate approval or repeat unsuccessful attempts without useful correction. We introduce CoEvoke, a cross-domain framework that evokes these interactions during trajectory collection. Controlled perturbations create recoverable difficulties, while restricted reference-based guidance directs investigation. The resulting dataset contains 4,567 reconstructable trajectories over 4,130 software-engineering and reasoning tasks, linking public interactions to evidence, decisions, and task-native outcomes. Separate experiments over 2,287 same-task pairs show feedback increases of 47.72-100 percentage points across seven perturbation groups; guidance has smaller, model-dependent effects. With identical training tasks, decision-record counts, and updates, perturbation-enriched judge training improves ACPBench-Hard success from 35.38% to 42.12% (+6.73 points). SWE verifier training gains 7.60-9.40 points over interface-matched untrained references. Workflow and post-training evaluations preserve task-solving topology with unperturbed inputs and no private-reference guidance. These results support designing collection conditions to obtain corrective supervision that improves collaborative decisions with frozen solving agents.
