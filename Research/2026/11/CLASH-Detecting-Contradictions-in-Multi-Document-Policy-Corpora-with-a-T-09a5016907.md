---
title: "CLASH: Detecting Contradictions in Multi-Document Policy Corpora with a Two-Stage LLM framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36774"
tags: ["CLASH", "政策冲突检测", "多文档"]
---

# CLASH: Detecting Contradictions in Multi-Document Policy Corpora with a Two-Stage LLM framework

提出CLASH两阶段LLM框架检测多文档政策冲突，F1达0.840-0.921。

[阅读原文](https://arxiv.org/abs/2611.36774)

## 内容

arXiv:2611.36774v1 Announce Type: cross
Abstract: Different individuals revise multiple organizational documents at different times. As a result, rules that apply to the same employee may contradict each other, and these conflicts often go unnoticed until someone follows one rule while violating another. Manual review is not scalable. A corpus of 1,700 clauses yields over 1.5 million possible pairs. We present CLASH, a framework based on large language models (LLM) that operates in two stages. First, it retrieves potentially conflicting clause pairs using context-enriched embeddings and contradiction-aware reranking, and then verifies each remaining pair within its source document. On two multi-document policy corpora and a contract corpus, CLASH achieves F1 scores between .840 and .921, while natural language inference (NLI) and whole-document prompting reach at most .340 in matched comparisons. The gain comes from giving the model document context at both stages. When applied unchanged to public corpora, the framework identified five actual contradictions, three in a university's regulations and two in a federal agency's personnel policies. We manually verified each against the source documents.
