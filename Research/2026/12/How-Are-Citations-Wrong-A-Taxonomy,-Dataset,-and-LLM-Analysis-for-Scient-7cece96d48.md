---
title: "How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38957"
tags: ["VeriCite", "引用错误", "分类体系"]
---

# How Are Citations Wrong? A Taxonomy, Dataset, and LLM Analysis for Scientific Citation Misrepresentation

提出九类引用错误分类体系与1453条人工标注数据集，并评测8个LLM的细粒度引用核验表现。

[阅读原文](https://arxiv.org/abs/2611.38957)

## 内容

arXiv:2611.38957v1 Announce Type: new
Abstract: Citations are important in scientific communication, yet they are frequently misused, either by distorting real sources or by fabricating nonexistent ones. Existing work lacks both a finegrained taxonomy of incorrect citations and resources for explanation annotation. To fill this gap, we introduce VeriCite, comprising a taxonomy of incorrect citations, a manually annotated dataset of 1,453 citations, and a benchmark for fine-grained citation verification. Our taxonomy defines nine distinct citation-error categories plus a Correct label. Each incorrect citation is annotated with both an error category and a researcher-written explanation, supporting future work on explainable detection. We benchmark eight LLMs spanning open-weight and closed-source paradigms, three parameter scales, and both thinking and no-thinking modes. Our analysis yields four findings: (i) open-weight and closed-source models perform comparably at the frontier, (ii) the benefit of thinking appears to be task-dependent, averaging +13.0 macro-F1 on the ten-way taxonomy but only +1.4 when the ten-way taxonomy is reduced post hoc to a binary correct/incorrect decision, (iii) model scaling behavior is metric and mode dependent rather than universally beneficial, and (iv) error categories requiring semantic understanding remain the hardest across all models, and are also where thinking yields its largest gains. We release the taxonomy, the annotated dataset, the benchmark, and all evaluation scripts to support future work on citation verification and explainable citation verification.
