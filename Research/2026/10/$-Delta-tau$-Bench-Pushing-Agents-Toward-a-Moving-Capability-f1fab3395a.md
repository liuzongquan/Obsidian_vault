---
title: "$\\Delta\\tau$-Bench: Pushing Agents Toward a Moving Capability"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34238"
tags: ["Δτ-Bench", "Agent基准", "工具生态"]
---

# $\Delta\tau$-Bench: Pushing Agents Toward a Moving Capability

论文发布Δτ-Bench，含42个领域1588个多轮任务与六个连续生态状态，最强模型任务成功率仅42.3%，并提出生态管理器Steward维护工具与程序性知识。

[阅读原文](https://arxiv.org/abs/2610.34238)

## 内容

arXiv:2610.34238v1 Announce Type: new
Abstract: In this paper, we introduce $\Delta\tau$-Bench, an executable agent benchmark that models the structural evolution of large tool ecosystems. In $\Delta\tau$-Bench, independently evolving services continually reshape how tasks can be accomplished: familiar tools may disappear or be replaced, while more efficient alternatives emerge amid overlapping functionality and noisy documentation. Against this moving capability frontier, we evaluate whether agents can proactively discover efficient tool-use paths and promptly revise their accumulated procedural knowledge, bringing together demands that existing benchmarks fail to examine. $\Delta\tau$-Bench comprises 1,588 validated multi-turn tasks across 42 domains and six successive ecosystem states generated through capability-preserving transformations. Our evaluation shows that even the strongest evaluated model or harness achieves only 42.3% task success, while initial gains from existing skill-learning methods can not consistently translate into better adaptation as the ecosystem evolves. These findings motivate Steward, an ecosystem manager that jointly manages tools and procedural knowledge through incremental skill maintenance and dynamic provisioning during task execution. Experiments show that Steward sustains higher task success across ecosystem changes with lower skill-maintenance overhead, while improving both recovery from disrupted workflows and adoption of more efficient alternatives.
