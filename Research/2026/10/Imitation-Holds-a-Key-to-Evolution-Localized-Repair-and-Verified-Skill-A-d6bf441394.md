---
title: "Imitation Holds a Key to Evolution: Localized Repair and Verified Skill Acquisition for Adaptive Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16125"
tags: ["被动模仿", "局部修复", "技能获取"]
---

# Imitation Holds a Key to Evolution: Localized Repair and Verified Skill Acquisition for Adaptive Agents

提出被动模仿PI循环，通过局部修复与全任务验证获取技能，在600个冷启动组合任务中全部解决。

[阅读原文](https://arxiv.org/abs/2610.16125)

## 内容

arXiv:2610.16125v1 Announce Type: new
Abstract: An agent can retain successful trajectories without learning which part of an experience should repair a new discrepancy. We formulate passive imitation (PI) as an architectural loop that localizes a violated contract, extracts a local goal, proposes an effect-matched skill, tests a small patch, and retains evidence after full-task verification. We instantiate this loop as a deterministic symbolic controller and analyze its finite repair-query complexity under explicit identifiability and noninterference assumptions. Across ten simulated tool worlds, PI solves all 600 cold held-out composition tasks with three allowed small trials, compared with 6.17% for a whole-trajectory control, while an equally expressive compositional repair control matches PI. On an unseen tool revision, PI achieves 70.0% success versus 24.0% without small trials and 79.0% with self-trial enumeration; an exploratory 24-task adaptation stream subsequently raises first-submission success to 100%, supporting a limited correction-and-retention mechanism rather than a unique incentive advantage or general intelligence. The CPU-only implementation, integrity checks, and reproducible results are available at https://github.com/FriendOfYishan/PI.
