---
title: "fork() for Agents: Agent Kernel for Non-blocking LLM Orchestration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31727"
tags: ["Agent-Kernel", "子图恢复", "LLM编排"]
---

# fork() for Agents: Agent Kernel for Non-blocking LLM Orchestration

提出Agent-Kernel非阻塞运行时与子图恢复，失败恢复率达100%并约快10倍。

[阅读原文](https://arxiv.org/abs/2611.31727)

## 内容

arXiv:2611.31727v1 Announce Type: new
Abstract: LLM-based agents typically execute tool calls synchronously and discard completed work upon failure. Subgraph-selective recovery, re-executing only a failed node's transitive descendants, is a well-established pattern in distributed systems (Spark, Erlang/OTP, Dryad), and recent agent runtimes (Sherlock, AgentGit, Atomix) preserve completed work through verifiers, version control, or transactional tool boundaries. We present \textbf{Agent-Kernel}, a non-blocking runtime that ports this pattern to the LLM \emph{content plane}: its primitive, \textbf{Sub-Graph Recovery (SGR)}, fires on a raw exception with no trained verifier or planner, resets a failed node's descendants while preserving completed siblings, and composes each parent's text into its children's prompts (context inheritance), all on a durable substrate with a formal state-preservation guarantee. Across 14{,}434 runs on synthetic and standard benchmarks (tau-bench, Gaia2, AutomationBench, InterruptBench), SGR reaches full recovery within budget=3 where whole-trajectory replay exhausts (100\% vs.\ 55\%), and is roughly 10$\times$ faster than an adapted Sherlock rollback that also recovers. It matches ReAct-serial accuracy within noise on linear workloads while adding recovery and parallelism (up to 12.7$\times$ speedup) where structure permits. Ablation isolates SGR: removing it collapses success to 39.4\%.
