---
title: "ReviewSense: Cluster-Guided Evidence Selection for Actionable Review-to-Advice Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.16466"
tags: ["ReviewSense", "证据选择", "评论建议"]
---

# ReviewSense: Cluster-Guided Evidence Selection for Actionable Review-to-Advice Generation

提出ReviewSense聚类引导证据选择流程，五个代表点最接近专家建议且上下文更少。

[阅读原文](https://arxiv.org/abs/2510.16466)

## 内容

arXiv:2510.16466v3 Announce Type: replace
Abstract: Customer reviews are a rich but weakly structured source of operational feedback. We study ReviewSense, a cluster-guided evidence-selection workflow that converts review corpora into action-oriented advice for human decision support. Reviews are embedded with a sentence transformer, grouped by iterative cosine-similarity clustering with threshold decay, and reduced to compact evidence before Large Language Model (LLM) generation. Evaluating on dental and healthcare service reviews with expert judgment of actionability and annotator-based theme alignment, we find that a single central representative preserves the dominant cluster theme in 77.3% of cases but only 60.6% of secondary themes: central evidence captures main issues more reliably than minority concerns. Against fixed-generator LLM baselines, five cluster representatives yield the advice closest to expert recommendations while using a fraction of the raw-review context, whereas a single representative is not the strongest front-end. Across three domains the clustering assigns every review while remaining competitive with standard algorithms. Our contribution is therefore an empirical account of evidence selection as the controlling design variable in review-to-advice generation, delivered as an inspectable human-in-the-loop workflow rather than a new clustering algorithm or a general review summarizer.
