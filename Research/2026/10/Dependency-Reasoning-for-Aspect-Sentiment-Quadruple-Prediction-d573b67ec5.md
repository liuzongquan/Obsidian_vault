---
title: "Dependency Reasoning for Aspect Sentiment Quadruple Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14873"
tags: ["DRIFT", "依存句法", "情感四元组"]
---

# Dependency Reasoning for Aspect Sentiment Quadruple Prediction

提出DRIFT，将依存句法树线性化注入提示以做关系推理，在Rest15/Rest16达54.47%和64.10% F1。

[阅读原文](https://arxiv.org/abs/2610.14873)

## 内容

arXiv:2610.14873v2 Announce Type: replace
Abstract: Aspect Sentiment Quadruple Prediction (ASQP) is fundamentally a relational reasoning problem: identifying aspect-opinion-category-sentiment quadruples requires modeling structured dependencies, not merely sequential co-occurrence. Existing LLM-based approaches incorporate syntactic information indirectly, via retrieval-based demonstration selection or multi-stage training, rather than as unified, single-pass generation-time context. We present DRIFT, which linearizes dependency parse trees and injects them directly into LLM prompts as explicit relational context, enabling the model to reason over aspect-opinion dependencies rather than infer them from token proximity alone. DRIFT further integrates retrieval-augmented in-context learning and a syntax-aware LLM-based adjudication mechanism that complements exact-match evaluation under span-boundary variation. On SemEval Rest15, Rest16, and ACOS, DRIFT achieves the strongest performance among compared generative ASQP methods, reaching 54.47% and 64.10% F1 on Rest15 and Rest16, with consistent gains across short- and medium-distance aspect-opinion configurations; adjudication further shows exact-match metrics systematically underestimate semantically correct predictions.
