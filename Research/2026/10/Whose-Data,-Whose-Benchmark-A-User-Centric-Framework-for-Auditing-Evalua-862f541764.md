---
title: "Whose Data, Whose Benchmark? A User-Centric Framework for Auditing Evaluation Resources"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19268"
tags: ["基准审计", "用户中心框架", "评测资源"]
---

# Whose Data, Whose Benchmark? A User-Centric Framework for Auditing Evaluation Resources

提出用户中心基准审计框架，在7个维度审计16个评测资源，发现美国中心惯例占文本基准匹配信号的62.4-94.4%，且所有资源均未操作化目标用户语境。

[阅读原文](https://arxiv.org/abs/2610.19268)

## 内容

arXiv:2610.19268v1 Announce Type: new
Abstract: Benchmarks shape how model capabilities are measured and interpreted, yet their scores can obscure whose conventions, contexts, and judgments define successful performance. We introduce a user-centric audit framework that distinguishes users who contribute benchmark content from those whose needs evaluation results are intended to represent. The framework operationalizes seven dimensions across benchmark content, metadata, documentation, and scoring procedures. Across 16 resources, we find that American-centered conventions account for 62.4-94.4% of matched signals in 11 text benchmarks, while geographic visibility in five image-text resources is concentrated and strongly associated with national GDP share (mean Pearson r = 0.780; Spearman p = 0.778). Documentation reveals a systematic source-target gap: all 16 resources operationalize source-user context, but none operationalize target-user context. Paired scoring experiments further show that meaning-preserving answer variants reduce DROP exact-match accuracy from 100.0% to 33.3%, while TruthfulQA exhibits metric-dependent reductions in reference similarity. Our framework and documentation checklist make user assumptions auditable, clarifying what benchmark scores represent and where evaluation claims are supported.
