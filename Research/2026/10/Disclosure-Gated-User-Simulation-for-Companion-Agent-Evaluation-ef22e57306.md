---
title: "Disclosure-Gated User Simulation for Companion-Agent Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.00982"
tags: ["披露门控", "用户模拟", "伴侣智能体"]
---

# Disclosure-Gated User Simulation for Companion-Agent Evaluation

提出披露门控的用户模拟方法用于伴侣智能体评测，该组件对系统排名具有决定性影响。

[阅读原文](https://arxiv.org/abs/2609.00982)

## 内容

arXiv:2609.00982v2 Announce Type: replace-cross
Abstract: Playing the user with a large language model is standard in scalable evaluation, and has a repeatedly diagnosed failure: the simulated user is excessively cooperative, so a system under test can score by the number of questions it asks rather than by making the user willing to speak. We answer with a disclosure gate conditioning information release on the companion agent's behaviour: its state is a ladder of five ordered gates, merged onto three observable depth layers. We specify, ablate, and audit it. The gate is a load-bearing component of the environment: on a published companion-agent benchmark's English corpus, withdrawing per-example gate statements from training displaces the ranking of the 12 systems beyond the noise band of a seed re-run, while per-system scores show no detectable change. We state two acceptance criteria: a ranking must be order-preserving, and absolute scores must be scale-stable. Only one candidate passes both -- the simulator we release -- correlating at 0.993 with the published leaderboard. Prompting a frontier model instead barely moves the ranking while shifting every score up, invisible to ranking-only checks; we supply the specification, ablations, and downstream sensitivity analysis the benchmark's environment lacked.
