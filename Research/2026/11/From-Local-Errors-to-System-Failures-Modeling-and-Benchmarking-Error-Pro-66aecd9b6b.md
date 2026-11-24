---
title: "From Local Errors to System Failures: Modeling and Benchmarking Error Propagation in Multi-Agent LLM Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31063"
tags: ["REPA", "多智能体", "错误传播"]
---

# From Local Errors to System Failures: Modeling and Benchmarking Error Propagation in Multi-Agent LLM Systems

提出REPA结构化模型刻画多智能体LLM系统的错误传播，条件级相关为0.84。

[阅读原文](https://arxiv.org/abs/2611.31063)

## 内容

arXiv:2611.31063v1 Announce Type: cross
Abstract: In multi-agent systems (MAS) built on large language models (LLMs), errors can propagate through intermediate messages and compromise final answers. However, outcome-based evaluation obscures how agents amplify, attenuate, or correct these errors. We propose Response-Aware Error Propagation among Agents (REPA), a structural model that connects measured local responses to system-level error propagation. REPA separately estimates input assembly and agent processing across multiple error channels, while theoretical analysis relates local modeling errors to endpoint prediction error. Experiments span three Qwen base models, six MAS workflows, and ten knowledge and reasoning settings in ErrPropBench-10. REPA achieves a mean condition-level Spearman correlation of 0.84 across base models, compared with 0.47 for direct regression. Controlled experiments also demonstrate its utility for targeted recovery. REPA-guided retrieval-augmented generation (RAG) improves accuracy over no retrieval by an average of 19 percentage points with 16% additional tokens. By linking local agent behavior to system susceptibility, REPA provides an interpretable foundation for studying error propagation and developing targeted optimization in MAS.
