---
title: "Action-Value Calibration via Continuation Sharing for Long-Horizon Agentic Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37195"
tags: ["ConCal", "长程Agent", "信用分配"]
---

# Action-Value Calibration via Continuation Sharing for Long-Horizon Agentic Reinforcement Learning

提出ConCal递归延续值估计器，复用同一批次中共享延续证据校准动作价值，在ALFWorld与WebShop上比GiGPO提升2.87-6.78个百分点。

[阅读原文](https://arxiv.org/abs/2610.37195)

## 内容

arXiv:2610.37195v2 Announce Type: replace-cross
Abstract: Reinforcement learning for long-horizon agents relies on feedback from sequences of interactions, making credit assignment to individual actions difficult. Existing methods such as GiGPO compare actions at shared states to compute relative advantages, but estimate each action's value from a single sampled continuation. The resulting local credit remains sensitive to decisions made later in the trajectory. To address this problem, we propose ConCal (Continuation Calibration), a recursive continuation-value estimator that incorporates continuation evidence already present in a rollout batch. ConCal matches visits from the same task by their incoming state-action-state transitions, combines shared continuation evidence with each visit's own transition estimate, and propagates calibrated values backward to refine earlier action-value estimates. This reduces dependence on individual sampled continuations and mitigates local credit distortions without additional rollouts. Within matched groups, ConCal reduces relative-value error and improves agreement with held-out action orderings compared with estimates from individual continuations. With Qwen2.5-1.5B-Instruct and Qwen2.5-7B-Instruct, ConCal improves mean success rates over GiGPO by 2.87 to 6.78 percentage points on ALFWorld and WebShop. Our code is available at https://github.com/Yingjian-Chen/ConCal.
