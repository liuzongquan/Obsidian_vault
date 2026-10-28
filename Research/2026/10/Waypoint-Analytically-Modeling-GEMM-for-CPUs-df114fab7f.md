---
title: "Waypoint: Analytically Modeling GEMM for CPUs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34914"
tags: ["GEMM", "分块建模", "CPU推理加速"]
---

# Waypoint: Analytically Modeling GEMM for CPUs

提出GEMM解析模型Waypoint自动选最优分块，配套OPAM库在CPU上加速LLM推理1.36-1.98倍。

[阅读原文](https://arxiv.org/abs/2610.34914)

## 内容

arXiv:2610.34914v2 Announce Type: replace-cross
Abstract: High-performance General Matrix Multiplication (GEMM) implementations rely on breaking down GEMM into carefully selected tiles to achieve peak performance. We present Waypoint, a new analytical model to automatically identify the optimal tile size for a given hardware and input matrix shape. Waypoint estimates the achievable performance for a given tile choice by capturing all the architectural effects including interactions with memory hierarchy, instruction-level parallelism, and multi-threading. Using the estimates as a proxy, we search through the space of possible tile sizes to identify the one that maximizes performance. Additionally, Waypoint helps hardware designers estimate realistic performance on experimental hardware optimizations. We build a new GEMM library OPAM for CPUs that uses Waypoint to automatically break down GEMM and achieve performance that matches state-of-the-art GEMM libraries and helps accelerate LLM inference on CPUs achieving $1.36 - 1.98 \times$ speedups.
