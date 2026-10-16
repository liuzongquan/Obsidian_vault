---
title: "DataKernelBench: Can LLMs Optimize Database Queries on GPUs?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.25061"
tags: ["DataKernel", "GPU数据库", "LLM内核优化"]
---

# DataKernelBench: Can LLMs Optimize Database Queries on GPUs?

发布DataKernelBench，评估LLM将SQL转为TorchPlan并优化CUDA/Triton内核，最佳提速2.11倍。

[阅读原文](https://arxiv.org/abs/2608.25061)

## 内容

arXiv:2608.25061v3 Announce Type: replace-cross
Abstract: GPUs increasingly accelerate database systems, but query-specific peak performance still often relies on hand-written kernels. Existing LLM kernel benchmarks focus on machine learning operators, leaving irregular, heterogeneous, data-movement-heavy database-style operators untested. We introduce DataKernelBench, which translates SQL into validated PyTorch TorchPlan programs and evaluates LLMs that optimize either the core tensor-bounded snippet or the full query in CUDA or Triton through execution-guided repair. Across ten proprietary and open-weight models on TPC-H SF10 with an H100 GPU, the strongest full-query CUDA configuration achieves $2.11\times$ speedup over the TorchPlan baseline at full pass rate. We find that higher-performing implementations commonly use kernel fusion and execution-strategy changes, stronger models benefit most from full-query specialization, and workload context matters more than hardware context. To handle data larger than GPU memory, we extend TorchPlan with Dask-cuDF for on-demand partition loading on TPC-H SF100 with four H100 GPUs, achieving $2.54\times$ speedup.
Project page: https://kerneldf.github.io/datakernelbench
