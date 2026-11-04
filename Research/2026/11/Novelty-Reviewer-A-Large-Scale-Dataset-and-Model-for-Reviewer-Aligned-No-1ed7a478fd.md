---
title: "Novelty Reviewer: A Large-Scale Dataset and Model for Reviewer-Aligned Novelty Assessment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.06054"
tags: ["Novelty Reviewer", "同行评审", "新颖性评估"]
---

# Novelty Reviewer: A Large-Scale Dataset and Model for Reviewer-Aligned Novelty Assessment

发布10万余条评审的新颖性数据集，并构建文献感知的新颖性评估框架。

[阅读原文](https://arxiv.org/abs/2602.06054)

## 内容

arXiv:2602.06054v4 Announce Type: replace
Abstract: Assessing novelty in AI research is arguably the most consequential yet least reliable step in peer review. Reviewer judgments of novelty remain inconsistent and dependent on comparisons to prior work that are often incomplete. We release a large-scale Novelty Reviewer Dataset built from 102,021 official reviews of 37,899 ICLR and NeurIPS submissions (2022-2025). For each submission, it provides the reviewers' novelty statements, a paper-level novelty assessment, and a novelty score on a four-point scale. On top of this dataset, we build Novelty Reviewer, a literature-aware framework that learns how reviewers judge novelty and grounds these judgments in semantic comparisons to existing research. We fine-tune a large language model on the dataset to capture reviewer-aligned novelty evaluation behavior. Given a manuscript, the framework extracts structured representations of its ideas, methods, and claims; retrieves semantically related papers; and constructs a knowledge graph that enables concept-level comparison to prior work. Based on the retrieved evidence, the model produces calibrated novelty scores alongside human-like explanatory assessments, reducing overestimation and improving consistency relative to existing approaches. Furthermore, we analyze different LLMs' abilities to assess originality and detect potential conceptual plagiarism. We publicly release the dataset, the model, and the code with documentation to support research on automated novelty assessment and peer review.
