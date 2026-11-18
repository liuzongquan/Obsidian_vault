---
title: "Teaching Language Models to Narrow Boolean Patent Searches from Search Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22270"
tags: ["布尔检索", "专利检索", "搜索反馈"]
---

# Teaching Language Models to Narrow Boolean Patent Searches from Search Feedback

将38397份日本特许厅检索报告蒸馏为可执行检索策略，并用保留引用的收窄信用与策略级偏好学习两种离线方式训练模型收窄布尔查询。

[阅读原文](https://arxiv.org/abs/2611.22270)

## 内容

arXiv:2611.22270v1 Announce Type: cross
Abstract: Patent prior-art searchers issue Boolean queries line by line, broadening to find relevant documents and narrowing until candidates can be screened. We distill 38,397 Japan Patent Office search reports into executable expert strategies, re-execute them, and evaluate generated strategies by citation recall and the smallest set containing each citation. Prompted models write valid, high-recall strategies but leave citations in sets too large to screen. We adapt a generator offline from scored rollouts in two forms: strategy-level learning from a screening-aware strategy score, and line-level learning from citation-preserving narrowing credit, which upweights the query lines keeping a found citation in a smaller set. On shared rollouts, line-level credit outperforms strategy-level scores on screening measures; iterated, it cuts the median citation-containing set from 768 to under 50 and places more citations in sets under 100 documents than experts, at lower recall. Strategy-level preference learning reaches near-complete recall; the two forms are complementary.
