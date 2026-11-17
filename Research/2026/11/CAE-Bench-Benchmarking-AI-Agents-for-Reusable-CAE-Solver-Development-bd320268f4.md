---
title: "CAE-Bench: Benchmarking AI Agents for Reusable CAE Solver Development"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21273"
tags: ["CAE-Bench", "求解器开发", "Agent基准"]
---

# CAE-Bench: Benchmarking AI Agents for Reusable CAE Solver Development

发布CAE-Bench评测Agent开发可复用CAE求解器，显示公开用例表现好也可能在留出用例得零分。

[阅读原文](https://arxiv.org/abs/2611.21273)

## 内容

arXiv:2611.21273v1 Announce Type: new
Abstract: We developed CAE-Bench, a benchmark to evaluate AI agents on Computer-Aided Engineering (CAE) solver development. A CAE solver is more than a PDE solver; it must be able to generalize across various inputs, such as different boundary conditions, geometries, and material properties. CAE-Bench evaluates the generalizability of AI-developed CAE solvers by providing the same task, such as a heat transfer problem, multiple cases, with each case specifying an input. The AI agent develops a solver for a fixed task using only a few public cases, and the resulting solver is then tested on held-out cases, i.e., cases it has never seen before. We evaluate 12 models across a range of reasoning settings on 80 computational tasks. Our experiments show that even if a solver developed by an AI agent performs well on the public cases, it may even get 0 score on held-out cases. For tasks such as fluid dynamics problems, even the solver developed by GPT-6 Astra performs poorly on held-out cases. A data format and an SDK for task registration are provided, so the researcher can use the benchmark on their own infrastructure. We hope that CAE-Bench will help the community to develop AI agents that can develop reusable CAE solvers that generalize to various inputs.
