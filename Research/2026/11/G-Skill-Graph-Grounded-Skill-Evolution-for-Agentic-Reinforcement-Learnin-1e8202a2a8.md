---
title: "G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36935"
tags: ["G-Skill", "技能演化", "ALFWorld"]
---

# G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning

提出图锚定的技能演化框架G-Skill，用任务状态转移图代替孤立技能，支持跨轨迹复用与局部修正，在ALFWorld与WebShop优于技能基线。

[阅读原文](https://arxiv.org/abs/2611.36935)

## 内容

arXiv:2611.36935v1 Announce Type: new
Abstract: Equipping large language model agents with reusable skills improves exploration and generalization in agentic reinforcement learning. However, existing skill-learning methods typically distill trajectories into isolated skills via costly language-model generation and update the bank only by adding or removing whole skills, leaving cross-trajectory experience underutilized and local flaws hard to revise. We propose G-Skill, a graph-grounded skill evolution framework that represents accumulated experience as persistent task-specific state-transition graphs rather than standalone skills. Through Graph-Grounded Skill Construction, G-Skill exploits shared states across rollouts to derive dual-granularity Task Skills and Step Skills from graph structure without additional language-model generation. Through Skill Evolution, new rollouts expand each graph so task-level procedures and state-level action experience are continually refined in place and retrieved to guide subsequent policy learning, letting skills and the policy co-evolve. Experiments on ALFWorld and WebShop across two model families show that G-Skill outperforms existing skill-based baselines and improves diverse reinforcement learning methods, while ablations and analyses support its cross-trajectory path recombination and fine-grained local refinement. Code is available at https://github.com/XMUDeepLIT/G-Skill.
