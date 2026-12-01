---
title: "MOLDCAST: Contradiction Retrieval with a Single Inner Product"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38271"
tags: ["MOLDCAST", "矛盾检索", "内积索引"]
---

# MOLDCAST: Contradiction Retrieval with a Single Inner Product

提出MOLDCAST用单次内积打分实现矛盾检索，索引比SparseCL小40%，新构建基准上排序能力为SparseCL三倍。

[阅读原文](https://arxiv.org/abs/2611.38271)

## 内容

arXiv:2611.38271v1 Announce Type: new
Abstract: Contradiction retrieval is a task that asks a system to find, in a large corpus, the passages that contradict an input query statement. Past work has argued that cosine similarity cannot express this relation. We present MOLDCAST, a contradiction detector whose score is a single inner product, so that any standard vector index can apply it to a whole corpus. MOLDCAST describes each passage by learned slots, designed so that two passages clash when their values differ in slots to which both commit. On the standard benchmarks, MOLDCAST performs on par with SparseCL, the current method, with a 40% smaller index. However, we find that these benchmarks can largely be solved from the passage alone. We therefore build a new benchmark from real Wikipedia revisions that removes this shortcut. On it, MOLDCAST ranks contradictions above their confounders three times as often as SparseCL. An analysis shows that its values act as fingerprints of the numbers a sentence mentions. Code and data: https://github.com/semantic-systems/moldcast.
