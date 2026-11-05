---
title: "Large-Language-Model Discovery of Quantum LDPC Codes through Structured Concept Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.24808"
tags: ["量子LDPC", "LLM搜索", "概念演化"]
---

# Large-Language-Model Discovery of Quantum LDPC Codes through Structured Concept Evolution

用LLM结构化概念演化搜索量子LDPC码，在部分参数区间优于已发表lifted-product基准。

[阅读原文](https://arxiv.org/abs/2606.24808)

## 内容

arXiv:2606.24808v2 Announce Type: replace-cross
Abstract: Quantum low-density parity-check codes promise low-overhead error correction, but high-performing constructions remain hard to find. Here we introduce structured concept evolution, in which a large language model (LLM) evolves construction programs and their internal search strategies by modifying the finite group, protograph shapes or entry-assignment rule. We search for codes with fewer than $600$ data qubits and check weight at most $12$, optimizing $kd^2/n$ or the circuit-level logical error rate. Our method improves on published lifted-product benchmarks in selected parameter regimes, with exactly certified distances for the leading results. Circuit-level optimization typically yields lower logical error rates than $kd^2/n$ optimization, often despite smaller code distances. With the same evolution framework and step budget, the best LLM outperforms all random-mutation and hill-climbing runs on both objectives. Our results point to LLM-driven program search as an approach to designing general quantum LDPC codes.
