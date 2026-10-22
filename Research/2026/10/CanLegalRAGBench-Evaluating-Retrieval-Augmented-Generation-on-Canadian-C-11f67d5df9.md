---
title: "CanLegalRAGBench: Evaluating Retrieval-Augmented Generation on Canadian Case Law"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.30497"
tags: ["CanLegalRAGBench", "法律RAG", "加拿大判例"]
---

# CanLegalRAGBench: Evaluating Retrieval-Augmented Generation on Canadian Case Law

发布基于真实查询与专家标注的加拿大判例RAG评测基准，发现8-29%的生成论断无检索文档支持。

[阅读原文](https://arxiv.org/abs/2605.30497)

## 内容

arXiv:2605.30497v3 Announce Type: replace
Abstract: RAG-based legal assistants have been growing in popularity, but LLM hallucinations remain a key issue and potentially undermines justice. While benchmarks have been developed to evaluate progress, many rely on synthetic queries rather than realistic legal scenarios. Moreover, Canadian law remains underrepresented in existing evaluations. To address this gap, we introduce CanLegalRAGBench, a Canadian legal QA benchmark based on realistic queries and expert-annotated answers grounded in case law. Our evaluation shows that retrieval performance is sensitive to design choices and that open-source embedding models are competitive with closed source models. However, it also reveals the limitation of automatic evaluations that penalize systems for retrieving alternative relevant documents. We also find that generated answers often diverge from gold responses, either with hallucinations or by producing overly detailed or irrelevant content, with 8-29% of claims not being supported by the retrieved documents. We hope this benchmark will help drive continued progress in addressing limitations of legal RAG systems.
