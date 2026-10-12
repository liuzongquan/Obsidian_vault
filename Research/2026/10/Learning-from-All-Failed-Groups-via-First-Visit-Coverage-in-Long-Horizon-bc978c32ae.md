---
title: "Learning from All-Failed Groups via First-Visit Coverage in Long-Horizon Agentic Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.22724"
tags: ["CovGPO", "智能体", "稀疏奖励"]
---

# Learning from All-Failed Groups via First-Visit Coverage in Long-Horizon Agentic Tasks

提出CovGPO，在全失败组中使用首次访问覆盖分配优势，缓解长程智能体任务中的信用陷阱，提升ALFWorld和WebShop表现。

[阅读原文](https://arxiv.org/abs/2607.22724)

## 内容

arXiv:2607.22724v2 Announce Type: replace-cross
Abstract: Group-based policy optimization has been increasingly used to train large language model (LLM) agents from sparse outcome rewards by comparing trajectories or steps within a group. However, on difficult long-horizon agentic tasks, we found this comparison suffers from a sampling imbalance: repeated or low-effect actions dominate the high-probability region of the policy, leaving useful state-changing actions under-sampled. This imbalance produces many all-failed rollout groups, where the relative advantages within such a group provide no direction for updating the policy. Consequently, the sampling imbalance and the all-failed groups collapse into a self-perpetuating credit trap: failure-dominated sampling yields no learning signal, allowing repeated low-effect actions to persist. To break this trap, we propose Coverage-conditioned Group Policy Optimization (CovGPO), which uses first-visit observation coverage only when all samples in a group receive zero outcome reward. Specifically, within such groups, CovGPO assigns higher relative advantages to state-exploring actions without corrupting the original reward signal, as reaching new observations is a prerequisite for task success. Experiments on two challenging agentic benchmarks, ALFWorld and WebShop, show that CovGPO consistently improves over group-based baselines, with particularly large gains on hard tasks.
