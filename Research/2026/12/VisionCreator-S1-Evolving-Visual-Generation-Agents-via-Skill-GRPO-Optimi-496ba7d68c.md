---
title: "VisionCreator-S1: Evolving Visual-Generation Agents via Skill-GRPO Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01112"
tags: ["VisionCreator-S1", "Skill-GRPO", "视觉生成智能体"]
---

# VisionCreator-S1: Evolving Visual-Generation Agents via Skill-GRPO Optimization

提出视觉生成智能体VisionCreator-S1，用双技能协同与Skill-GRPO对离散文本技能做梯度优化，在三个基准超越无技能基线。

[阅读原文](https://arxiv.org/abs/2612.01112)

## 内容

arXiv:2612.01112v1 Announce Type: new
Abstract: Native visual-generation agents now handle long-horizon, multi-image workflows, but face two practical bottlenecks during reinforcement learning (RL) training. First, the inability to accumulate experience across rollouts prevents the agent from leveraging past successes and failures, slowing the evolution of its agent behaviors. Second, the reliance on black-box visual-generation tools introduces tool-induced reward noise, as the policy is unfairly penalized for failures rooted in a tool's inherent capability boundary, leading to unstable and inefficient training. To address these challenges, we propose VisionCreator-S1, an agent that casts skill-augmented RL as a nested optimization problem through two coupled innovations. First, Dual-Skills co-evolves an agent-skill set to reuse self-reflection patterns from historical rollouts, and a tool-skill set that dynamically maps each tool's capability boundary through world-reflection. Second, Skill-GRPO treats discrete text skills as learnable variables. To overcome the non-differentiability of text skills, it gracefully alternates between numerical gradient descent for the policy weights and textual gradient descent for the discrete skill sets. By contrasting high- and low-advantage trajectories, it approximates a direction-consistent textual gradient in the agent's behavior feature space. Extensive experiments on VCR-Bench, GEdit-Bench, and MultiBanana demonstrate that VisionCreator-S1 consistently outperforms the skill-free baseline VisionCreator-R1.
