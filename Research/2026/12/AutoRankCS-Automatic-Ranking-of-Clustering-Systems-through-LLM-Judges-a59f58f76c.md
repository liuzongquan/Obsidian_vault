---
title: "AutoRankCS: Automatic Ranking of Clustering Systems through LLM Judges"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04124"
tags: ["AutoRankCS", "LLM评判", "聚类评估"]
---

# AutoRankCS: Automatic Ranking of Clustering Systems through LLM Judges

论文提出无参考的聚类系统排序框架AutoRankCS，用LLM按精确率与召回率打分，仅需5-10%样本即可复现金标准排序。

[阅读原文](https://arxiv.org/abs/2612.04124)

## 内容

arXiv:2612.04124v1 Announce Type: new
Abstract: Evaluating text clustering typically requires gold labels, which are expensive to obtain at scale. We present AutoRankCS, a reference-free framework that decomposes clustering quality as two prompt-based judgement tasks: precision (are a cluster's items mutually coherent?) and recall (were equivalent items wrongly split apart?). Together, these reveal whether a system over-merges unrelated items or over-splits coherent ones, with item-level judgements that illustrate each failure. Given competing clustering systems over the same corpus, AutoRankCS samples a small subset of items, obtains binary LLM judgements on each axis, and ranks systems by the fraction of items judged error-free. This reference-free ranking reproduces the gold B3 metric ordering at Kendall tau=0.76 for precision and tau=0.57 for recall across six dataset families (where tau=0 indicates no association and tau=1 perfect agreement). Importantly, judging roughly 5-10% of a corpus already suffices to preserve the full system ranking. Our results hold across two backbone LLMs tested as judges.
