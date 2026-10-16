---
title: "KV$^2$: A Self-Refining KV Cache"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03198"
tags: ["KV^2", "KV缓存压缩", "选择性重建"]
---

# KV$^2$: A Self-Refining KV Cache

提出KV^2查询无关KV缓存压缩，先轻量打分再选择性重建，RULER 16K在2%预算下平均分超次优40点以上。

[阅读原文](https://arxiv.org/abs/2610.03198)

## 内容

arXiv:2610.03198v2 Announce Type: replace
Abstract: The memory footprint of the key-value (KV) cache constrains the practical use of long-context models, and it dominates cost when one prefilled context must later serve many different queries. In this reusable setting, query-agnostic compression trades cost against quality: lightweight estimators are cheap but less accurate, whereas full-context reconstruction scoring is more accurate yet reprocesses the entire prompt. We introduce KV$^2$, a query-agnostic KV-cache compression method based on selective reconstruction. KV$^2$ first uses a lightweight proxy scorer to identify informative in-context tokens, then reprocesses only this subset to compute final eviction scores. On RULER, Needle-in-a-Haystack, and LongBench, KV$^2$'s margin over baselines widens as the budget tightens: on RULER 16K at a 2% KV-cache budget it improves the average score over the next-best baseline by more than 40 percentage points, and on LongBench it attains the highest average across 2%-10% budgets at lower compression-stage runtime and peak memory than full-context reconstruction. Reusable KV-cache compression thus does not require reprocessing the full context. Our code is available at https://anonymous.4open.science/r/KVsquared-0B97.
