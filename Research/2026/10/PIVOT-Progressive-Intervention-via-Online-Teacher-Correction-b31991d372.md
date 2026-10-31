---
title: "PIVOT: Progressive Intervention via Online Teacher Correction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40576"
tags: ["PIVOT", "教师纠正", "RLVR"]
---

# PIVOT: Progressive Intervention via Online Teacher Correction

PIVOT将教师纠正片段插入学生轨迹并施加token级KL监督，逻辑游戏avg@8从19.5%提升到35.6%。

[阅读原文](https://arxiv.org/abs/2610.40576)

## 内容

arXiv:2610.40576v1 Announce Type: new
Abstract: Reinforcement learning from verifiable rewards (RLVR) is limited by sparse outcome-level feedback on hard reasoning tasks: when all rollouts in a group fail, rewards provide no learning signal. Stronger teachers can provide additional guidance, but this raises a central question: how can such signals be incorporated into RLVR to support successful rollouts while remaining learnable for the student? We distinguish two complementary mechanisms: trajectory-level intervention, which improves access to reward-bearing trajectories, and token-level supervision, which provides dense targets to guide student learning. Our controlled experiments show that either mechanism alone can remain insufficient, motivating their combination. We therefore introduce PIVOT, which inserts teacher-generated corrections into student rollouts and applies token-level KL supervision to these segments alongside the RLVR objective. Beyond their combination, we systematically analyze where to intervene and how to supervise, yielding a recipe for effective guidance. Across hard logic games and mathematical reasoning benchmarks, PIVOT consistently outperforms existing methods, nearly doubling mean avg@8 on logic games from 19.5% for the best-performing baseline to 35.6%.
