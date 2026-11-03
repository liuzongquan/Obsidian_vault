---
title: "VerusWeave: A Benchmark for Proof Repair in Concurrent Verus Programs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00287"
tags: ["VerusWeave", "证明修复", "并发程序"]
---

# VerusWeave: A Benchmark for Proof Repair in Concurrent Verus Programs

提出首个并发Verus程序证明修复基准，含75个聚焦任务和17个模块变体，评估编码代理自动修复能力。

[阅读原文](https://arxiv.org/abs/2611.00287)

## 内容

arXiv:2611.00287v1 Announce Type: cross
Abstract: Concurrent software underpins critical infrastructure, including operating systems and databases, yet thread interactions can have bugs that bypass conventional testing. Verus extends Rust with formal verification capabilities, enabling developers to specify, implement and prove the correctness of concurrent code in the same language. Although coding agents have been explored for automated proof construction, existing Verus benchmarks offer limited coverage of concurrency-specific examples that connect atomic operations to abstract protocols.
To address this gap, we introduce VerusWeave, the first benchmark dedicated to concurrent proof repair, derived from four open-source projects. It comprises 75 focused tasks and 17 full-module variants that exercise features used to verify low-level concurrent code. Tasks remove selected proof annotations and require agents to fill gaps, while preserving executable code and specifications. The evaluation harness validates repairs using Verus and a change checker, recording solutions, execution traces, and resource usage. An initial evaluation of four general-purpose coding-agent harnesses achieved 75-85% success on focused tasks and 29-47% on full-module variants, highlighting the challenge of autonomous module-wide repairs. VerusWeave provides a reusable foundation for evaluating automated proof construction for concurrent software.
