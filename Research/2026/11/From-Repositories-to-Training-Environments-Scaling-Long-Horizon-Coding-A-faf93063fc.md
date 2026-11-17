---
title: "From Repositories to Training Environments: Scaling Long-Horizon Coding Agents with Environment Evolution Loop"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21152"
tags: ["RepoFactory", "环境进化", "RepoHorizen"]
---

# From Repositories to Training Environments: Scaling Long-Horizon Coding Agents with Environment Evolution Loop

论文提出RepoFactory将仓库转为可验证训练环境，生成10,159个环境，训练后NL2Repo-Bench提升22.6个百分点。

[阅读原文](https://arxiv.org/abs/2611.21152)

## 内容

arXiv:2611.21152v1 Announce Type: new
Abstract: Training coding agents for long-horizon tasks requires environments with verifiable feedback. Existing pipelines often follow a linear process that ends with validation, establishing usability but providing little guidance on improving training value. Recursive self-improvement (RSI) often requires model rollouts or model training followed by downstream evaluation, with costs and feedback delays amplified on long-horizon tasks. How can we use timely, reliable proxy signals to improve training value and synthesize environments at scale? We present RepoFactory, an automated pipeline that converts real repositories into verifiable environments where agents build complete projects from scratch given a language specification. Its Environment Evolution Loop optimizes a multiplicative objective combining validity, structural coupling, and implementation scope through proxy feedback. RepoFactory produces 10,159 environments across 17 software domains. Training Qwen3.5-35B-A3B on these environments yields RepoHorizen-35B-A3B, which achieves gains of 22.6 percentage points on NL2Repo-Bench and 8.5 points on average across five benchmarks covering long-horizon coding and agentic tasks in real-world production settings, compared with 17.5 and 6.4 points without environment evolution. These results highlight the training value of RepoFactory environments and the additional gains from the Environment Evolution Loop.
