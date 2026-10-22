---
title: "VerifierBench: Benchmarking the Generation of Executable Verifiers for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28679"
tags: ["验证器生成", "智能体评测", "可执行验证"]
---

# VerifierBench: Benchmarking the Generation of Executable Verifiers for LLM Agents

发布VerifierBench，评估智能体为任务生成可执行验证器的能力与失效模式。

[阅读原文](https://arxiv.org/abs/2610.28679)

## 内容

arXiv:2610.28679v1 Announce Type: cross
Abstract: Agents need reliable ways to validate their outputs, both when completing tasks and when filtering synthetic training data. We study verifier generation: from the instruction and environment available for solving a task, an agent writes an executable verifier that must accept every valid solution and reject invalid ones. We introduce VerifierBench, a benchmark of 222 tasks from six agent benchmarks spanning tool-call, state-based, and code verification, with 4,993 hidden test cases that include alternative valid solutions and attacks; Verifier4Verifier (V4V), a six-check audit, screens its source verifiers and test suites. Across 19 models in a common agent harness, normalized balanced accuracy ranges from 10.6 to 62.1, with generated verifiers consistently rejecting invalid solutions more reliably than they accept valid ones. This apparent strength can mask overly restrictive verification: most false rejections in the analyzed records come from verifiers that accept no tested solution to a task. Case studies reveal unsupported assumptions about solution formats, tool use, and code changes that exclude valid solutions. These errors survive self-testing because agents test solutions that share the verifier's mistaken assumptions, or submit verifiers without confirming that any correct solution passes. These findings suggest testing both whether a verifier accepts a correct solution and whether it accepts other solutions permitted by the task. The project page and dataset are publicly available.
