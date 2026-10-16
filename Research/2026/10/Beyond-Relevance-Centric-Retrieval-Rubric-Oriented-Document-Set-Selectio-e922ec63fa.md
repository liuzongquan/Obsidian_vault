---
title: "Beyond Relevance-Centric Retrieval: Rubric-Oriented Document Set Selection and Ranking"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.19747"
tags: ["SetwiseEval", "Rubric4Set", "文档集排序"]
---

# Beyond Relevance-Centric Retrieval: Rubric-Oriented Document Set Selection and Ranking

提出SetwiseEvalKit与Rubric4Setwise，从评估到优化文档集选择，在长短场景均保持最优生成效果。

[阅读原文](https://arxiv.org/abs/2607.19747)

## 内容

arXiv:2607.19747v3 Announce Type: replace
Abstract: As large language models and AI agents become the primary consumers of search results, document set quality determines the upper bound of downstream generation. Yet existing evaluation systems remain confined to scoring documents independently and aggregating via nDCG, ignoring inter-document interactions (redundancy, conflict, complementarity) and unable to answer what makes one document set better than another. To address these issues, we propose a complete evaluate-diagnose-optimize framework. We design SetwiseEvalKit, a three-level, nine-dimension document set evaluation benchmark covering both short-form and long-form scenarios, comprising approximately 28K high-quality evaluation rubrics. We systematically evaluate 12 rerankers: even the best method achieves no more than 45% coverage, cross-document coordination dimensions are universally weak, and no single method maintains top performance across both settings. Building on this, we propose Rubric4Setwise, a training-free method that converts rubric-based evaluation criteria into document set selection signals, achieving the best downstream generation performance with fewer documents and search rounds. It is the only method that maintains state-of-the-art results across both scenarios, validating the effectiveness of closing the loop from evaluation to optimization.
