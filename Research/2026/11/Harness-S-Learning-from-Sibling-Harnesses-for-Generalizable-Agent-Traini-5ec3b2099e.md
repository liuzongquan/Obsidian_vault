---
title: "Harness-S: Learning from Sibling Harnesses for Generalizable Agent Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04277"
tags: ["Harness-S", "智能体训练", "兄弟执行框架"]
---

# Harness-S: Learning from Sibling Harnesses for Generalizable Agent Training

提出Harness-S利用兄弟执行框架救援失败轨迹，在AppWorld/SWE-Gym/DBBench提升策略性能。

[阅读原文](https://arxiv.org/abs/2611.04277)

## 内容

arXiv:2611.04277v1 Announce Type: new
Abstract: Harness evolution from a common base exhibits Locality, Complementarity, and Nonstationarity: variants repair different failures, and their utility changes as the policy learns. Rather than seeking a universally superior harness, we introduce Harness-S to selectively rescue failures of a base execution system through sibling harnesses and transfer the resulting capabilities into a single policy that remains effective under the original harness. Directional Harness Evolution develops specialized sibling harnesses along distinct repair directions, forming a reusable Sibling Harness Pool that remains fixed during policy training. Complementary Harness Rescue Training invokes this pool only when all initial attempts under the base harness fail. The same policy generates fresh rollouts under selected auxiliary harnesses, and these trajectories replace the failed group for reinforcement learning. An Adaptive Harness Router selects the Top-k variants using Harness Behavior Profiles and voting across multiple LLMs. Policy-aware profile re-anchoring refreshes this evidence as the policy learns. Across AppWorld, SWE-Gym, and DBBench, the trained policy substantially outperforms policy-only training when returned to the original base harness. Behavioral analyses and held-out cases support the transfer of harness-elicited behaviors into the policy itself. Reusing the router for Rank-1 inference provides additional gains at the same executor rollout count.
