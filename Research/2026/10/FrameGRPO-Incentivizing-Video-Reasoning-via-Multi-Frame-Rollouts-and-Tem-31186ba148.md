---
title: "FrameGRPO: Incentivizing Video Reasoning via Multi-Frame Rollouts and Temporal Credit"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26022"
tags: ["FrameGRPO", "视频推理", "多帧rollout"]
---

# FrameGRPO: Incentivizing Video Reasoning via Multi-Frame Rollouts and Temporal Credit

提出FrameGRPO，用多帧rollout构造多样视觉证据并加门控时间效率奖励，优于标准GRPO。

[阅读原文](https://arxiv.org/abs/2610.26022)

## 内容

arXiv:2610.26022v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards, particularly Group Relative Policy Optimization (GRPO), has improved video reasoning in multimodal large language models. However, standard video GRPO varies only linguistic trajectories while conditioning every rollout in a group on the same sampled frames, which can produce homogeneous rewards and weaken group-relative learning when the shared visual evidence is insufficient or distracting. We propose \textbf{FrameGRPO}, a simple and effective reinforcement-learning framework that requires neither auxiliary networks nor changes to the model architecture. Specifically, FrameGRPO combines two lightweight components: (1) \textbf{Multi-Frame Rollouts}, which use only uniform temporal subsampling of a single maximal-frame decode to construct aligned views that diversify visual evidence and reasoning trajectories; and (2) \textbf{Gated Temporal Efficiency Credit}, which selectively reinforces a correct lower-ratio trajectory when all rollouts in a fixed full-ratio reference subset fail, without imposing an unconditional preference for fewer frames. Extensive experiments across diverse video understanding and reasoning benchmarks demonstrate robust overall improvements over standard GRPO, highlighting temporal-view diversification as an effective mechanism for exploration and credit assignment in video MLLMs.
