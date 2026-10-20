---
title: "Security and Privacy Taxonomy Generation from Mobile App Reviews"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.09049"
tags: ["隐私分类体系", "应用评论", "TaxoScale"]
---

# Security and Privacy Taxonomy Generation from Mobile App Reviews

构建60余万条隐私安全相关应用评论语料，提出TaxoScale流水线实现大规模分类体系自动扩展。

[阅读原文](https://arxiv.org/abs/2608.09049)

## 内容

arXiv:2608.09049v2 Announce Type: replace
Abstract: Mobile app reviews are a rich, continuously renewing source of how users experience privacy and security, yet existing taxonomies of these concerns are hand-crafted and cannot keep pace with the evolving nature of the data. Automating taxonomy construction is the natural response, but scalability is the core challenge: current LLM- and clustering-based methods are developed for scientific corpora of a few thousand documents and do not extend to app review collections numbering in the hundreds of thousands. We address this gap in two ways. First, we filter app reviews for privacy- and security-related content, yielding a comprehensive corpus of over 600K reviews. Second, we introduce TaxoScale, a pipeline that handles taxonomy construction at this scale by extending an expert-defined taxonomy via Recursive Hierarchical Clustering and LLM-based node naming. TaxoScale outperforms strong automatic-taxonomy baselines on path, level, coverage, and novelty metrics, and discovers novel branches absent from prior taxonomies. We publicly release our code and data to support reproducibility and future research.
