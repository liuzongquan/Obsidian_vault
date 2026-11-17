---
title: "ResBench: Benchmarking LLM-Generated FPGA Designs with Resource Awareness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2503.08823"
tags: ["ResBench", "FPGA", "LUT资源"]
---

# ResBench: Benchmarking LLM-Generated FPGA Designs with Resource Awareness

发布首个以硬件资源为核心的FPGA HDL生成基准，含12类56题并自动测LUT用量。

[阅读原文](https://arxiv.org/abs/2503.08823)

## 内容

arXiv:2503.08823v3 Announce Type: replace-cross
Abstract: Field-Programmable Gate Arrays (FPGAs) are widely used in modern hardware design, yet writing Hardware Description Language (HDL) code for FPGA implementation remains a complex and time-consuming task. Large Language Models (LLMs) have emerged as a promising tool for HDL generation, but existing benchmarks for LLM-based code generation primarily focus on functional correctness while overlooking hardware resource usage. Furthermore, current benchmarks offer limited diversity and do not fully represent the wide range of real-world FPGA applications. To address these shortcomings, we introduce ResBench, the first resource-focused benchmark explicitly designed to distinguish between resource-optimized and inefficient LLM-generated HDL code. ResBench consists of 56 problems across 12 categories, covering applications from finite state machines to financial computing. Our open-source evaluation framework automatically tests LLMs by generating Verilog code, verifying correctness, and measuring resource usage. The experiments, which primarily analyze Lookup Table (LUT) usage, reveal significant differences among LLMs, demonstrating ResBench's capability to identify models that generate more resource-optimized FPGA designs.
