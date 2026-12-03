---
title: "EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03276"
tags: ["EmbodiEvo", "具身智能体", "经验进化"]
---

# EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents

提出EmbodiEvo用执行反馈持续演化经验图，在多个具身基准上提升成功率。

[阅读原文](https://arxiv.org/abs/2612.03276)

## 内容

arXiv:2612.03276v1 Announce Type: cross
Abstract: As environments and task demands change, previously useful experience may become less effective, requiring embodied agents to continually evolve their stored experience. Experiences are inherently interdependent: revising one can alter when and how others apply, calling for experiences and their relations to evolve together. We present EmbodiEvo, a self-improvement framework that uses execution feedback to drive continual experience evolution. At its core is a Compositional Experience Graph that explicitly represents experiences and their relations. State-Grounded Experience Composition retrieves paths connecting current and target states, composing experiences from different tasks to guide execution in new tasks. Joint Experience Evolution uses execution trajectories and usage feedback to jointly plan updates to experiences and their relations while accounting for their dependencies. Extensive experiments demonstrate that EmbodiEvo continually improves held-out task success, outperforming the strongest baselines by 9.0%, 5.7%, and 10.0% on EB-Habitat, EB-ALFRED, and EmbodiedCLBench benchmarks, respectively.
