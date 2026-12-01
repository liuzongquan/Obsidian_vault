---
title: "Zero-Mem: Zero-Token Memory Operations for LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29377"
tags: ["Zero-Mem", "零token记忆", "Agent记忆"]
---

# Zero-Mem: Zero-Token Memory Operations for LLM Agents

提出Zero-Mem，用实体-上下文图与时间层级组织记忆，记忆操作零LLM调用，耗时降57.6%。

[阅读原文](https://arxiv.org/abs/2607.29377)

## 内容

arXiv:2607.29377v2 Announce Type: replace
Abstract: LLM agents need memory to act consistently over long interactions, yet many systems use additional LLM calls to operate that memory. Generating intermediate records and mediating their retrieval adds recurring token and time costs, while omitted or merged details can obscure the original evidence. We ask whether structured memory access requires generation at all. Zero-Mem introduces \emph{zero-token memory operations}: no step outside final question answering invokes an LLM or consumes LLM input or output tokens; encoder computation is accounted for separately. Zero-Mem preserves original interaction traces as its source of record. It organizes the traces in two complementary ways. An entity--context graph exposes connections across interactions, while a temporal hierarchy preserves conversational locality and session state. For each query, Zero-Mem weighs the two views, retrieves from both, and follows their structure to recover supporting relations or surrounding context. Deterministic calibration first discards conflicting evidence and then keeps the reader's answer grounded in the retrieved traces. Only the final-QA reader invokes an LLM. Across long-memory and long-context question-answering benchmarks, Zero-Mem achieves competitive performance while eliminating LLM calls and LLM-token consumption from memory operations. With the same final-QA reader and context budget, it reduces memory-operation time cost by 57.6\% relative to the fastest compared baseline. Ablations support the contribution of the two views and their query-dependent coordination. Overall, the results show that structured agent memory need not generate an intermediate representation of the past. The code and implementation details are available at \textcolor{blue}{https://github.com/Zero-Mem/Zero-mem}.
