---
title: "Search-by-Answer Bias in Retrieval Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11396"
tags: ["检索偏差", "稠密检索", "答案先验"]
---

# Search-by-Answer Bias in Retrieval Models

揭示稠密检索器的search-by-answer偏差：更偏好包含模型已知答案对象的段落，即使关系错误。

[阅读原文](https://arxiv.org/abs/2611.11396)

## 内容

arXiv:2611.11396v1 Announce Type: new
Abstract: Dense retrievers are meant to select passages that match a query's semantic specification. We show they suffer from search-by-answer bias: they favor passages that mention answer objects the model knows (scores as likely), over passages that support valid alternative answers. We test this with controlled factual contrasts from LAMA/TREx. For each retriever, we measure how strongly the model scores the canonical object over an alternative object using a token-prediction head, and ask whether this score predicts passage rankings. Across eight retrievers, including DPR, Spider variants, Contriever, E5, and Qwen3-Embedding, larger token-prediction scores consistently predict higher retrieval scores for passages containing the corresponding object. This holds when passages differ only in the answer object, and even when the passage that mentions the high-scoring object expresses a wrong relation. Dense retrieval thus exhibits search-by-answer bias during passage selection, shaping which evidence is retrieved.
