---
title: "SafeDiSTL: Decomposing Joint Constraints for Safe Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13737"
tags: ["SafeDiSTL", "多智能体RL", "STL约束"]
---

# SafeDiSTL: Decomposing Joint Constraints for Safe Multi-Agent Reinforcement Learning

提出SafeDiSTL用信号时序逻辑鲁棒性做联合约束下的信用分配，在多个协同任务中提升安全成功率。

[阅读原文](https://arxiv.org/abs/2610.13737)

## 内容

arXiv:2610.13737v1 Announce Type: cross
Abstract: Cooperative multi-agent tasks often impose constraints on a shared objective or collective safety. A team level violation cost function can measure this constraint outcome, but does not distinguish which agents' actions most strongly influence that violation. We present SafeDiSTL, a constrained multi-agent reinforcement learning framework that allows for credit assignment even with joint constraint measurements. We use Signal Temporal Logic (STL) robustness to measure episode-level violation through running-maximum cost increments. Smooth full-episode robustness and differentiable dynamics provide action sensitivities, which allocate each cost increment across agents at the same decision time. These sensitivities account for delayed effects when weighting agents' shares of each cost increment. We study the framework in cooperative payload transport, connected navigation, and networked traffic control tasks. SafeDiSTL achieves 1.6-5.1x the safe-success rate in transport, improves navigation safe-success by 11.1%, and delivers 50-68% more throughput in traffic when compared to constrained baselines. Results demonstrate a strong improvement of the learned policy in dealing with shared constraint while retaining the performance of unconstrained policies.
