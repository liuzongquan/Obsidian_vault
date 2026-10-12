---
title: "Claim-Gated Source-Risk Auditing for Generative Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.29145"
tags: ["声明门控审计", "生成式搜索", "来源风险"]
---

# Claim-Gated Source-Risk Auditing for Generative Search

提出生成式搜索的声明门控来源风险审计规范，并用参考检查器验证记录契约的可执行性。

[阅读原文](https://arxiv.org/abs/2609.29145)

## 内容

arXiv:2609.29145v2 Announce Type: replace
Abstract: A generative search answer can cite a supported passage yet omit a source relationship that changes its interpretation. We specify a claim-gated audit of the query-source-answer tuple. An omission is resolved only when relationship evidence, answer adoption, materiality, and disclosure are all observed; incomplete evidence remains unresolved rather than being treated as independence. The specification separates this endpoint from citation support and review priority, and binds decisions to versioned evidence spans. A reference checker makes the record contract executable. On an exhaustive synthetic suite, it reproduces all 81 three-state predicate combinations and rejects 192 deliberately malformed records. Common-guard baselines and predicate ablations isolate endpoint logic from missing-evidence handling, while controlled transitions check support separation and evidence removal. These are finite contract-conformance results, not detector accuracy or evidence of improved user outcomes. We define the independent annotation, held-out evaluation, and paired utility tests still required to establish semantic validity and deployment benefit.
