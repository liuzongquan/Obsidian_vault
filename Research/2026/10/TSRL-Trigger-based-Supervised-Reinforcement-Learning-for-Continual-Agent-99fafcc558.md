---
title: "TSRL: Trigger-based Supervised Reinforcement Learning for Continual Agent Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17726"
tags: ["TSRL", "持续学习", "灾难性遗忘"]
---

# TSRL: Trigger-based Supervised Reinforcement Learning for Continual Agent Training

提出基于触发的监督强化学习TSRL，仅在失败状态激活SFT，持续学习中比SFT->RL多保留9.6分能力。

[阅读原文](https://arxiv.org/abs/2610.17726)

## 内容

arXiv:2610.17726v1 Announce Type: cross
Abstract: Large language model (LLM) agents excel at complex, multi-step tasks but suffer from catastrophic forgetting during continual learning--acquiring new skills often degrades previously mastered capabilities. Existing post-training paradigms face a fundamental trade-off: Supervised Fine-Tuning (SFT) is sample-efficient but prone to severe forgetting, while Reinforcement Learning (RL) preserves prior capabilities but converges slowly without expert guidance. To bridge this gap, we introduce Trigger-based Supervised Reinforcement Learning (TSRL), a framework that integrates the strengths of both paradigms through an adaptive, state-dependent expert supervision mechanism. TSRL employs RL as the optimization backbone, activating SFT selectively on "hard states" where the policy fails. Theoretically, we show that restricting supervision to failure states derives an upper bound on the cumulative parameter updates, thereby reducing forgetting compared to full SFT. Empirically, TSRL achieves consistent gains across three agent benchmarks (ALFWorld, WebShop, and Deep Search) at both 7B and 32B scales. In continual learning scenarios, our method retains up to 9.6 points more capability on prior tasks than SFT->RL baselines, while matching or exceeding target-task performance.
