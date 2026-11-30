---
title: "To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37373"
tags: ["AgentInputLab", "输入优化", "LLM Agent"]
---

# To Optimize or Not to Optimize: When Input Optimization Helps and Hurts LLM Agents

开源工具包AgentInputLab将23种输入优化算法归为五类，实验表明输入优化收益取决于任务与执行环境而非普遍有效。

[阅读原文](https://arxiv.org/abs/2611.37373)

## 内容

arXiv:2611.37373v1 Announce Type: new
Abstract: LLM agents consume heterogeneous requests, retrieved evidence, and interaction histories whose usefulness depends on how they are prepared for the task. Comparing alternative input interventions therefore requires accounting for both the task state and the execution setting. We introduce \textsc{AgentInputLab}, an open and extensible toolkit that turns input optimization from a collection of isolated techniques into a controlled decision problem: \emph{which eligible intervention, if any, should be applied to the current agent state?} Within this toolkit, we organize 23 representative algorithms into a five-family taxonomy. Our empirical study evaluates these operations across three interactive arenas on multiple local and hosted LLM backbones. We evaluate each intervention against a standard unoptimized baseline for its arena and backbone, as well as conducting state-matched comparisons for representative interventions. The central finding is that input optimization is conditional rather than uniformly beneficial: leading choices shift across arenas and execution stacks, gains vary with the observed input state, and stronger intervention intensity can reverse local gains. These setting-dependent patterns hold consistently across both Official and Valid scoring. Seven selectors built on our decision framework show how observable input signals and selective non-intervention shape routing performance relative to matched random and fixed-policy baselines. By coupling shared state and intervention interfaces with common-support paired comparisons, {\textsc{AgentInputLab}} provides reusable infrastructure for task-aware input preparation and evidence for selecting operations by their downstream utility.
