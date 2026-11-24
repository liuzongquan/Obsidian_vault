---
title: "Queryable Gaussian View Index: Retrieval, Localization, and Agentic View Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41373"
tags: ["QGVI", "视图检索", "高斯场景"]
---

# Queryable Gaussian View Index: Retrieval, Localization, and Agentic View Search

构建可查询高斯视角索引，支持语义视图检索、RGB定位与图像条件目标视角搜索，智能体策略正确率90.4%。

[阅读原文](https://arxiv.org/abs/2610.41373)

## 内容

arXiv:2610.41373v3 Announce Type: replace
Abstract: Given an existing 3D Gaussian scene and calibrated references, we seek camera poses and views that answer text, RGB, or image-and-instruction queries. RGB localization recovers a source camera; a target-view instruction can require a different camera while preserving the referenced scene content. Queryable Gaussian View Index (QGVI) supports these requests through a semantic view index that binds structured captions and observations to calibrated camera poses. QGVI-T retrieves indexed candidates with BM25. QGVI-A uses this interface and geometric source localization (QGVI-I) as tools, sharing candidate poses, observations, and query conditions marked satisfied, violated, or unknown. Unmet conditions guide camera proposals and rendered checks. Supported answers exit early; unresolved queries return insufficient evidence within a shared search budget. We construct a nine-scene benchmark, including city-scale environments, covering semantic view retrieval, RGB localization with out-of-map rejection, and image-conditioned target-view search. Under GPT assessment on the development cohort, QGVI-A returns confirmed correct views for 90.4\% of target-view queries, compared with 26.8\% for one-shot Retrieve + Select. This comparison evaluates complete policies with different information and call budgets; QGVI-A achieves higher coverage at lower answer precision. The benchmark separates semantic satisfaction, source-camera accuracy, and acceptance decisions.
