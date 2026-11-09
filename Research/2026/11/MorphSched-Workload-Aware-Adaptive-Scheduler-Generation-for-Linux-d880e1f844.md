---
title: "MorphSched: Workload-Aware Adaptive Scheduler Generation for Linux"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08509"
tags: ["MorphSched", "BPF调度器", "LLM代码生成"]
---

# MorphSched: Workload-Aware Adaptive Scheduler Generation for Linux

提出LLM驱动的sched_ext调度器合成系统MorphSched，120种配置上前台指标平均提升26.5%，最高87.3%。

[阅读原文](https://arxiv.org/abs/2611.08509)

## 内容

arXiv:2611.08509v1 Announce Type: cross
Abstract: Modern Linux scheduling increasingly requires workload-specific policies to meet the dynamic performance needs of heterogeneous applications. The recent sched\_ext framework enables custom BPF schedulers, but building practical policies still requires coordinating Rust user-space control logic, BPF scheduling callbacks, generated user-kernel interfaces, and strict eBPF verifier constraints. This paper presents MorphSched, an LLM-driven system for synthesizing complete Rust+BPF sched\_ext schedulers. MorphSched profiles target workloads under Linux EEVDF to construct dynamic, workload-specific optimization objectives, and uses a scaffold-constrained generation pipeline to translate scheduling intent into deployable scheduler implementations. To improve synthesis reliability, MorphSched separates implementation repair from strategy search: verifier, build, and runtime failures are handled through a DAG-structured repair process, while performance feedback is accumulated in an evolutionary memory pool to refine high-level scheduling strategies across iterations. We evaluate MorphSched across 120 machine/workload/interferer configurations on a real Linux kernel. The generated schedulers compile, pass eBPF verification, load successfully, and remain stable throughout our benchmark runs without manual edits to generated scheduler source code. Across these configurations, MorphSched improves the primary foreground metric over EEVDF by 26.5% on average and up to 87.3%. In selected comparisons, the generated schedulers are also competitive with representative hand-written sched\_ext schedulers. These results show that scaffold-constrained, system-grounded LLM generation can be a practical tool for exploring workload-specific Linux scheduling policies.
