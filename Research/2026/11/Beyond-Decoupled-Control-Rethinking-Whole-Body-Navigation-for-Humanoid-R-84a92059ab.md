---
title: "Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37799"
tags: ["HumiAct", "人形机器人", "全身导航"]
---

# Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots

HumiAct将高层推理规划器与共享VLA策略及全身控制器耦合，并用潜在动作引导降低外观依赖。

[阅读原文](https://arxiv.org/abs/2611.37799)

## 内容

arXiv:2611.37799v1 Announce Type: cross
Abstract: Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning planner with a shared vision-language-action policy and whole-body controller for coordinated planning, locomotion, and manipulation. We establish a training and evaluation ecosystem spanning heterogeneous datasets and physics-based simulation with paired-route protocols. Paired runs on the same routes reveal a vision dependence dilemma. Camera feedback helps the humanoid stay on course, yet changing image appearance alone degrades performance due to reliance on scene-specific cues. We introduce latent action guidance to distill action-conditioned motion priors from cross-embodiment navigation and manipulation trajectories into the shared policy, reducing appearance sensitivity without inference overhead. Built on GR00T, HumiAct's single shared policy outperforms fine-tuned baselines and separately trained specialists on direct navigation, planner-guided navigation, manipulation, and tasks that combine navigation with physical interaction. We further validate the system on a real humanoid across navigation and interaction tasks. Together, HumiAct and its data-to-robot ecosystem advance humanoid navigation toward unified whole-body intelligence.
