---
title: "Needwise: Generation-Free Conversational Recommendation from Need-Level Typed Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31175"
tags: ["Needwise", "对话推荐", "类型化决策"]
---

# Needwise: Generation-Free Conversational Recommendation from Need-Level Typed Decisions

提出Needwise用类型化决策替代生成式对话推荐，在Google Local上以更低成本取得更优排序。

[阅读原文](https://arxiv.org/abs/2611.31175)

## 内容

arXiv:2611.31175v1 Announce Type: new
Abstract: Conversational recommenders must rank items against needs that catalogs record only in part, while users add, withdraw and reverse needs and switch between requests. LLM rankers re-read the dialogue at every turn: they are slow, and their ordering does not show which needs an item meets. We show that a conversational recommender can be built from typed decisions instead: named questions over fixed options, answered with option probabilities rather than generated text. On each turn, one typed request maps the message onto the catalog's fields, keeps what no field expresses in the user's words, and decides how the turn changes each earlier need. Needwise then ranks candidates must-first: the needs on the kind of item, its place and its price form a tier, and within it one holistic decision and need-level verdicts (supported, contradicted or unknown) are combined with equal weight (Needwise-HF). With the graded attributes withheld from the records, so that needs must be inferred from names, descriptions and reviews, Needwise-HF ranks Google Local requests significantly better than GPT-6 Sol (0.383 against 0.343 nDCG@10) and is not significantly different from the strongest LLM ranker on Google Local and Yelp; these comparisons keep their sign under every treatment of unrecorded attributes we test. It costs a fraction of GPT-6 Sol's API price and answers in 2.5 s at the median on Google Local, against 5.6 s for GPT-6 Sol. In conversations, the typed state keeps the ranking across switches and returns, but it recognizes only 19-27% of withdrawn needs.
