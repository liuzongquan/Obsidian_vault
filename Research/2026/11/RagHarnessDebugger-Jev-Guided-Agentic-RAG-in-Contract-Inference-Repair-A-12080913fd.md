---
title: "RagHarnessDebugger: Jev-Guided Agentic RAG in Contract Inference Repair Auditing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22991"
tags: ["RAG修复", "可解释审计", "ContractNLI"]
---

# RagHarnessDebugger: Jev-Guided Agentic RAG in Contract Inference Repair Auditing

提出记录并审计RAG修复决策的框架，暴露聚合指标掩盖的修复失败，准确率提升约3.6个点。

[阅读原文](https://arxiv.org/abs/2611.22991)

## 内容

arXiv:2611.22991v1 Announce Type: new
Abstract: Agentic systems using retrieval-augmented generation (RAG) must repair their own answers by gathering more evidence, testing alternative policies and deciding if, when, and what repairs are needed. Yet how do we know if a system's repairs are working when metrics like accuracy can be misleading? We present RagHarnessDebugger, a framework that records every repair decision in a Jev-guided harness for contract inference and audits the record to facilitate complete debugging of all decisions taken during a RAG repair journey. RagHarnessDebugger checks that each trace is intact, that each validation applies to the candidate it is counted for, and which answers the acceptance rule can reach. We tested our approach on ContractNLI non-disclosure agreements with two reader models and a replication set of separate contracts. Our debugger's audit layer exposed failure patterns that were hidden under aggregate metrics, policies acceptance cost of repairs vs regressions and policy acceptance gap of 77% and 76% of available but unrealised repairs on development and replication sets. Our audit, together with a labeled error analysis and replay mechanism, allowed following the execution path all the way to the terminal decision - uncovering where missing repairs became lost. Our revised harness improved accuracy over the initial BM25-only baseline by 3.6 points on development contracts and 3.7 points on the replication set, and even improved our full contract access reference score by 1.1 on development and 2.4 on replication set. While our work here demonstrates how the debugger can conduct decision root-cause analysis for missed repairs, the true value lies with providing this debugger for judgment visibility serving continuous improvement of RAG decisions and their explainability.
Keywords: agentic RAG, AI evidence repair, harness explainability, counterfactual replay, Jev, ContractNLI
