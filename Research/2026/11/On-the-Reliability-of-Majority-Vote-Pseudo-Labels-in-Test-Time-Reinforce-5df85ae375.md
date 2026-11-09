---
title: "On the Reliability of Majority-Vote Pseudo-Labels in Test-Time Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09872"
tags: ["TTRL", "多数投票", "DPO"]
---

# On the Reliability of Majority-Vote Pseudo-Labels in Test-Time Reinforcement Learning

分解测试时强化学习中多数投票伪标签误差，提出PC-Dr.DPO，在30个设置中24个达到或超过最强TTRL基线。

[阅读原文](https://arxiv.org/abs/2611.09872)

## 内容

arXiv:2611.09872v1 Announce Type: new
Abstract: Test-time reinforcement learning (TTRL) adapts pretrained language models to unlabeled target-domain data using self-generated pseudo-labels, whose reliability remains poorly understood. We analyze majority-vote supervision for TTRL with online Direct Preference Optimization (DPO) and decompose its error into population-majority bias and prompt-dependent finite-rollout variation. Because population-majority bias is generally unidentifiable without external supervision, we focus on mitigating the downstream effects of finite-rollout variation. We propose \emph{Prompt-Conditional Distributionally Robust DPO (PC-Dr.DPO)}, which conditions within-prompt robust reweighting on observed vote reliability to make updates from sampling-sensitive prompts more conservative. We further introduce a cache-based mechanism to reduce self-supervised forgetting during online adaptation. Across six mathematical and knowledge-intensive reasoning benchmarks and five model backbones, PC-Dr.DPO matches or outperforms the strongest TTRL baseline in 24 of 30 settings.
