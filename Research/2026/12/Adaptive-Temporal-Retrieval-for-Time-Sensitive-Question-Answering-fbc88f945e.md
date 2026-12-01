---
title: "Adaptive Temporal Retrieval for Time-Sensitive Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39979"
tags: ["TempoRAG", "时间敏感问答", "检索策略"]
---

# Adaptive Temporal Retrieval for Time-Sensitive Question Answering

提出TempoRAG，在稠密索引上加时间策略与查询路由器，在时间敏感问答上优于固定时间窗过滤。

[阅读原文](https://arxiv.org/abs/2611.39979)

## 内容

arXiv:2611.39979v1 Announce Type: new
Abstract: Answers to many questions change over time, yet standard retrieval-augmented generation (RAG) ranks passages by semantic similarity alone and makes no explicit decision about whether to retrieve or which dates the evidence should cover. TempoRAG adds a temporal policy on top of one dense index: a two-head query router (retrieval necessity; current, historical, or timeless), a date window whose width follows the question's time cue, a sufficiency loop, and date-aware sentence selection. We compare one frozen configuration with no retrieval, standard RAG, a fixed +/-2-year filter, and a TempRALM-style year-decay ranker, with an extractive reader, answer projection, and entity cut shared by all retrieving systems. The policy ties the fixed filter on 77 templated questions (exact match 0.948 vs. 0.935, McNemar p=1.0), beats it on 193 questions about six held-out entities (0.762 vs. 0.684, p=6.1e-5), and has a non-significant containment edge on 500 TimeQA questions (0.296 vs. 0.270, p=0.117), while clearly beating the decay ranker there (0.234, p=5.4e-4). Ablations attribute most of the gains to the entity cut and the sentence selector; the sufficiency loop adds latency but no answers. Finally, a DeBERTa-v3 router trained on 80,145 questions with LLM labels, a year rule, and counterfactual minimal pairs removes the rule router's hand-written trivia list: it matches the rule router's answer correctness on all 770 test questions, raises counterfactual-probe accuracy from 12/36 to 29/36 over a regex-label router, and has a confidence ECE of 0.056, but it does not beat the rules.
