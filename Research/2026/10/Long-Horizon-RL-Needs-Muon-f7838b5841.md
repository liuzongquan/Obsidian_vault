---
title: "Long-Horizon RL Needs Muon"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20256"
tags: ["Muon", "长时程RL", "异步训练"]
---

# Long-Horizon RL Needs Muon

研究单次采样异步RL配方，结合Muon优化器与令牌平均损失，在仓库级问题求解上提升训练成功率。

[阅读原文](https://arxiv.org/abs/2610.20256)

## 内容

arXiv:2610.20256v1 Announce Type: cross
Abstract: Long-horizon agents must coordinate reasoning, tool use, and environment feedback over extended interactions. Learning from sparse outcome rewards requires weighting trajectories of different lengths and updating the policy while rollouts are still being collected. We examine a single-rollout asynchronous recipe combining Muon, token-averaged loss, truncated importance sampling, and auxiliary length and tool-error penalties. Single-rollout sampling allows asynchronous learning without waiting for multiple trajectories for the same issue. We study optimizer choices and recipe components for repository-level issue resolution across two model families. The evaluated training runs show higher training success with the full recipe than with the baselines.
