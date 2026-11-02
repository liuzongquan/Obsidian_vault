---
title: "Comparative Evaluation of LLM-Based Review Paradigms for Academic Paper Quality Assessment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41391"
tags: ["同行评审", "ICLR 2025", "评分校准"]
---

# Comparative Evaluation of LLM-Based Review Paradigms for Academic Paper Quality Assessment

比较五种LLM审稿范式、三种输入与三个模型，232篇ICLR 2025投稿上直接评分与排序 rank 相关相当，但阈值校准问题突出。

[阅读原文](https://arxiv.org/abs/2610.41391)

## 内容

arXiv:2610.41391v1 Announce Type: new
Abstract: Growing submission volumes have renewed interest in using large language models (LLMs) to support peer review. It remains unclear how such evaluation should be structured, how much the model matters, and whether LLM scores predict research impact. We evaluate five paradigms across three input representations and three LLMs on 232 stratified ICLR 2025 submissions. Direct absolute rating matches comparative ranking on rank correlation with human scores, yet compresses most predictions above the accept threshold, flagging almost none of the papers reviewers scored below it. A base-rate-matched recalibration control locates the cause: comparative ranking supplies placement, not better ordering, and after recalibration Direct Rating reaches higher agreement than Elo while making 24% as many API calls. Abstract-only input beats full-paper summarization, and model choice matters as much as paradigm choice. Replicating on all 11,513 scored submissions reproduces these patterns, shows absolute agreement depends on the evaluated set's score spread, and finds none beating an always-reject baseline in accuracy. Human scores track citations better than any paradigm, with one exception: Group Rating retains its citation correlation after controlling for human scores, and alone ranks within the accepted pool. Ranking quality alone cannot assess review quality; calibration, thresholds, model, and target outcome all matter.
