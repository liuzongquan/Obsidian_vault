---
title: "WEAVE: Weaving Real-World Code Evolution into Dependency-Structured Tasks for Benchmarking and Training Code Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22039"
tags: ["WEAVE", "代码智能体", "PR依赖图"]
---

# WEAVE: Weaving Real-World Code Evolution into Dependency-Structured Tasks for Benchmarking and Training Code Agents

提出WEAVE框架，将已验证的PR历史构造成依赖结构化可执行任务，并引入Graph Credit度量依赖一致的部分进展。

[阅读原文](https://arxiv.org/abs/2610.22039)

## 内容

arXiv:2610.22039v2 Announce Type: replace-cross
Abstract: Real-world software engineering rarely consists of isolated changes. Features, migrations, and systematic fixes often unfold across multiple pull requests (PRs), requiring coordinated modifications across a repository. Yet most executable repository-level benchmarks retain a single issue or PR as the task unit, while existing multi-PR settings rely on coarse aggregation and structure-agnostic evaluation. This mismatch obscures dependencies among changes and limits progress measurement and learning signals for long-horizon code agents. We introduce WEAVE, a framework that transforms verified PR histories into executable, dependency-structured tasks. WEAVE leverages repository-calibrated typed change loci to organize related PRs into bounded DAGs and instantiate each as a unified executable task. We further introduce Graph Credit, a deterministic, test-grounded metric that measures dependency-consistent partial progress and supports dense, verifiable rewards for reinforcement learning. Experiments on task construction, agent evaluation, supervised fine-tuning, and reinforcement learning show that WEAVE yields coherent executable tasks, enables more faithful progress measurement than flat scoring, and provides effective supervision and verifiable rewards for training code agents.
