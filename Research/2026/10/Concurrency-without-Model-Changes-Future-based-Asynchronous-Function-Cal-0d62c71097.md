---
title: "Concurrency without Model Changes: Future-based Asynchronous Function Calling for LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.15077"
tags: ["AsyncFC", "异步函数调用", "LLM智能体"]
---

# Concurrency without Model Changes: Future-based Asynchronous Function Calling for LLMs

提出AsyncFC纯执行层框架，解耦LLM解码与函数执行并支持函数间并行，无需微调或改协议，在编码任务端到端加速1.4倍且保持准确率。

[阅读原文](https://arxiv.org/abs/2605.15077)

## 内容

arXiv:2605.15077v2 Announce Type: replace-cross
Abstract: Function calling, also known as tool use, is a core capability of modern LLM agents but is typically constrained by synchronous execution semantics. Under these semantics, LLM decoding is blocked until each function call completes, resulting in increasing end-to-end latency. In this work, we introduce AsyncFC, a pure execution-layer framework that decouples LLM decoding from function execution, enabling overlap between model decoding and function execution as well as inter-function parallelism when dependencies permit. AsyncFC layers over existing models and unmodified function implementations, requiring no fine-tuning or changes to the standard synchronous function-calling protocol. On coding tasks, AsyncFC achieves a $1.4\times$ end-to-end speedup while preserving task accuracy. Furthermore, these results reveal that LLMs possess a native capability to reason over symbolic futures that represent unresolved execution results, enabling an asynchronous paradigm for model-tool interaction.
