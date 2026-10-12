---
title: "Measuring and Mitigating Solution Mode Collapse in RLVR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11064"
tags: ["Re:Max", "模式崩塌", "RLVR"]
---

# Measuring and Mitigating Solution Mode Collapse in RLVR

发布ModeBench测量RLVR后解法多样性，发现正确模式概率集中，Re:Max回放缓冲提升成功率与解法多样性。

[阅读原文](https://arxiv.org/abs/2610.11064)

## 内容

arXiv:2610.11064v2 Announce Type: replace-cross
Abstract: A language model (LM) can usually answer the same question in more than one way, but reinforcement learning with verifiable rewards (RLVR) is indifferent to which correct answer a model produces. A solution will earn the same reward whether it is the thousandth copy of a familiar answer or one the model has never produced before. Yet, there is potential value in having the model retain multiple correct solutions as it is trained. For instance, multiple modes may give users a choice and provide problem-solving strategies that improve overall model performance. Here, we introduce ModeBench, a benchmark of multi-solution tasks in which the verifier returns both correctness and mode discovered. We then use ModeBench to measure how solution diversity changes under RLVR post-training. We find that RLVR post-training concentrates probability onto fewer correct modes even as accuracy holds or improves, and moreover, that frontier models are already highly concentrated. We then introduce our solution, Re:Max, which stores one verified example per discovered mode in a replay buffer and trains on those stored modes uniformly. A solution found once is, therefore, practiced as often as one found repeatedly. Across three model scales, two RL objectives, and harder task constructions, replay improves both how often a policy succeeds and how many different ways it can succeed.
