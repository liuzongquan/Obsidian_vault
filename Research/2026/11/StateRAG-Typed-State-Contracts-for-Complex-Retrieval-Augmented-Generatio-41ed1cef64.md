---
title: "StateRAG: Typed State Contracts for Complex Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 87
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25379"
tags: ["StateRAG", "类型化状态", "RAG控制"]
---

# StateRAG: Typed State Contracts for Complex Retrieval-Augmented Generation

提出StateRAG将检索控制表示为外部类型化状态，在LongBench等11项指标中10项最佳，宏平均EM/F1超ReAct约6点。

[阅读原文](https://arxiv.org/abs/2605.25379)

## 内容

arXiv:2605.25379v3 Announce Type: replace
Abstract: Complex retrieval-augmented generation requires evidence retrieval and control over what to retrieve next, which paths to explore, whether evidence is sufficient, and which intermediate results to retain. Existing RAG paradigms encode these decisions through method-specific model contexts, traversal procedures, verification signals, and memory. We introduce StateRAG, which represents retrieval control as a typed state external to the final reader. The state records the query plan, typed traversal path, candidate evidence, verification verdict, and reusable artifacts, with defined field semantics and designated update sources. Ordered role operators propose field values, and the controller validates and commits accepted proposals. A one-time compact-evidence check may select Bypass. Otherwise, the controller combines the committed verdict with the remaining budget to select Release, Revise, or Fallback. The final reader is invoked only after a terminal action and at most once per query. Among the evaluated methods, StateRAG achieves the best score on 10 of 11 reported quality metrics across LongBench, QASPER, and DocVQA. Its LongBench macro-average EM and F1 exceed ReAct by 6.3 and 6.1 percentage points, and its largest task-level gain is 9.8 F1 points on MuSiQue. Under normalized model-size weighting, StateRAG records lower mean LLM-token use per query than ReAct across all five workloads. In a matched LongBench control, the typed, role-owned carrier exceeds a free-form shared carrier by 1.3, 2.2, and 3.0 percentage points in macro EM, F1, and accuracy, with 6.2% lower mean RET. Removing TAM, MARS, or SMP lowers every reported LongBench and QASPER ablation metric.
