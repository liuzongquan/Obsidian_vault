---
title: "The Coverage Selection Gap: Ranking, Not Generation, Limits LLM Rubric Construction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25557"
tags: ["评分规则", "覆盖选择差距", "M&A"]
---

# The Coverage Selection Gap: Ranking, Not Generation, Limits LLM Rubric Construction

研究M&A尽调中的自动评分规则构建，提出覆盖选择差距并分析候选生成与排序瓶颈。

[阅读原文](https://arxiv.org/abs/2611.25557)

## 内容

arXiv:2611.25557v1 Announce Type: cross
Abstract: Task-specific rubrics are increasingly used to evaluate open-ended language-model outputs, yet constructing comprehensive evaluation criteria from complex source documents remains challenging. We study automatic rubric construction in professional mergers and acquisitions (M&A) due diligence, where evaluation criteria must be inferred from task instructions and supporting documents without access to an expert-authored reference rubric. We introduce a multi-axis generation framework that explores complementary structural and free-form views of the source evidence to construct a broad pool of candidate evaluation criteria. To distinguish failures of criterion discovery from failures of candidate selection, we introduce the coverage-selection gap, which measures the difference between reference-free ranking and a reference-informed greedy diagnostic under a fixed selection budget. Developed on 16 tasks and evaluated on four held-out tasks, our framework achieves 0.876 macro recall against senior-authored reference rubrics under an LLM-based criterion-equivalence protocol. Ablation studies further show that introducing new structural search axes improves recall by 6-10 percentage points, whereas increasing generation volume along existing search directions yields at most 1.5 points. These findings suggest that, once a high-coverage candidate pool has been constructed, effective reference-free selection becomes a substantial bottleneck in document-grounded rubric construction.
