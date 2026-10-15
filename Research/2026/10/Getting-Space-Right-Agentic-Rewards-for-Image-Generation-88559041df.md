---
title: "Getting Space Right: Agentic Rewards for Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14852"
tags: ["SpatialCritic", "空间文生图", "课程强化学习"]
---

# Getting Space Right: Agentic Rewards for Image Generation

提出SpatialCritic智能体奖励模型与课程RL框架，8B骨干在SpaRW-Eval达95.1%验证准确率，超越320B模型。

[阅读原文](https://arxiv.org/abs/2610.14852)

## 内容

arXiv:2610.14852v1 Announce Type: cross
Abstract: Reinforcement learning (RL) is promising for spatial text-to-image generation, but existing work largely focuses on policy optimization, assuming accurate rewards and effective online rollouts. We observe in-domain gains with out-of-domain degradation, exposing two limitations: unreliable spatial rewards in open-world settings and rollouts lacking basic-to-complex progression. We propose a curriculum-guided RL framework. First, we introduce SpatialCritic, an agentic reward model equipped with a spatial perception harness that combines reusable verification guidance with specialized vision tools. We then construct spatial preference datasets through targeted counterfactual perturbations and perform agent-harness alignment to improve tool selection and evidence integration efficiently. Second, curriculum learning organizes shared foundational capabilities and their compositional dependencies in a capability graph for mastery-guided rollouts, periodic review, and targeted remediation. On SpaRW-Eval, SpatialCritic achieves 95.1% verification accuracy, outperforming 320B GLM-5.3-Flash with a 40x smaller 8B backbone and raising average baseline scores from 78.4 to 83.9 on SD3.5-Medium and 83.2 to 86.5 on BAGEL. Project page: https://xiaofeng-tan.github.io/projects/spatialcritic/
