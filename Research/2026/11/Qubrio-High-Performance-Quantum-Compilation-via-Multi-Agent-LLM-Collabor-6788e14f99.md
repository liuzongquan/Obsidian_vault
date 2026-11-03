---
title: "Qubrio: High-Performance Quantum Compilation via Multi-Agent LLM Collaboration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02269"
tags: ["Qubrio", "量子编译", "多智能体LLM"]
---

# Qubrio: High-Performance Quantum Compilation via Multi-Agent LLM Collaboration

Qubrio用三级分解的多智能体LLM框架做量子编译，在真实负载上运行时和保真度优于PowerMove。

[阅读原文](https://arxiv.org/abs/2611.02269)

## 内容

arXiv:2611.02269v1 Announce Type: cross
Abstract: Large Language Models (LLMs) offer an adaptable alternative to traditional quantum compilation heuristics, which bottleneck progress by demanding costly manual redesigns whenever hardware evolves. However, naive single-pass LLM approaches fail under the unique challenges introduced by quantum compilation. We introduce Qubrio, a practical agentic framework that significantly reduces heuristic redesigns through a three-level decomposition. By (1) partitioning programs into sequential operation stages, (2) deploying specialized agents for placement, routing and optimization, and (3) using disaggregated feedback for precise error correction, our system reliably navigates complex physical constraints. Beyond serving as a direct compiler, our LLM framework also uncovers novel strategies that facilitate convoy-style shuttling, substantially enhancing hardware concurrency without sacrificing fidelity. We further integrate these strategies into the previous state-of-the-art (SOTA) compiler, recovering a significant fraction of the LLM's performance advantages. On realistic workloads, our compiler achieves significant improvements in hardware runtime and program fidelity over the SOTA baseline PowerMove, seamlessly adapting to new hardware capabilities. Qubrio features an open user interface for practical use, and its code is publicly available at https://github.com/crosaa/Qubrio.
