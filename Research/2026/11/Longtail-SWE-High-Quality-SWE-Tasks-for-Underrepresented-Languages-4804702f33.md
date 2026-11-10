---
title: "Longtail-SWE: High-Quality SWE Tasks for Underrepresented Languages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10304"
tags: ["Longtail-SWE", "长尾编程语言", "求解-评审-修复"]
---

# Longtail-SWE: High-Quality SWE Tasks for Underrepresented Languages

发布覆盖13种小众语言的202个仓库级问题修复基准Longtail-SWE，用求解-评审-修复流水线保证测试质量。

[阅读原文](https://arxiv.org/abs/2611.10304)

## 内容

arXiv:2611.10304v1 Announce Type: cross
Abstract: Challenging repository-level benchmarks remain limited for many programming language ecosystems, where filtering scarce candidates with ambiguous descriptions or defective tests can discard valuable engineering problems. We introduce Longtail-SWE, a benchmark of 202 issue-resolution tasks across 13 languages with limited coverage in existing repository-level benchmarks: Clojure, Dart, Elixir, Erlang, F#, Haskell, Julia, Kotlin, Lua, OCaml, R, Scala, and Swift. Its construction uses a solver--judge--repairer pipeline: a solver attempts each candidate task, and a judge reviews the task together with the solver's trajectory and test results to guide revisions to tests and task descriptions. These revisions aim to correct tests that reject valid alternative implementations or accept incorrect solutions while retaining challenging tasks and preserving their intended requirements. We evaluate nine model configurations, including frontier models, and analyze task-solving performance, consistency across repeated attempts, and resource usage. We release all benchmark instances, executable environments, complete construction and evaluation tooling, and agent trajectories, together with an additional set of easier tasks to support evaluation of smaller models.
