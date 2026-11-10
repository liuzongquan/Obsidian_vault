---
title: "AgentOPSD: Turn-Level Credit Assignment via Recursive Belief Revision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12587"
tags: ["AgentOPSD", "信用分配", "ALFWorld"]
---

# AgentOPSD: Turn-Level Credit Assignment via Recursive Belief Revision

提出AgentOPSD用递归贝叶斯信念更新做轮级信用分配，7B模型ALFWorld成功率89.1%。

[阅读原文](https://arxiv.org/abs/2611.12587)

## 内容

arXiv:2611.12587v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards ordinarily spreads a single advantage over a whole trajectory, a granularity too coarse to isolate the few decisions on which success in a long, multi-turn interaction actually turns. Privileged self-distillation supplies denser supervision, but it leaves unanswered how a set of local teacher-student discrepancies should be converted into credit along a sequence. We introduce AgentOPSD, a critic-free scheme that assigns credit recursively, one interaction turn at a time. Inside a turn, the token-level log-probability gaps between a skill-conditioned self-teacher and the student are summed, and that sum acts as evidence in a recursive Bayesian update carried out in log-odds space; the resulting revisions reallocate the outcome-derived advantage across turns through a multiplier that is bounded and preserves its sign. With Qwen2.5-3B and Qwen2.5-7B as policy backbones on ALFWorld, the method improves consistently on GRPO and on self-distillation baselines, and attains 89.1% success at the 7B scale. Ablations attribute the gain to aggregating evidence at turn boundaries and to making the belief revision depend on history, rather than to the local gap by itself.
