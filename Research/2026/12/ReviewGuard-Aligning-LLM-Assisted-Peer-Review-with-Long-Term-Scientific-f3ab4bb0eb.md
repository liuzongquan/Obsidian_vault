---
title: "ReviewGuard: Aligning LLM-Assisted Peer Review with Long-Term Scientific Impact"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.24892"
tags: ["ReviewGuard", "同行评审", "引用预测"]
---

# ReviewGuard: Aligning LLM-Assisted Peer Review with Long-Term Scientific Impact

提出两阶段框架ReviewGuard，使LLM审稿对齐长期引用影响力，在被拒后发表子集上Spearman达0.776。

[阅读原文](https://arxiv.org/abs/2606.24892)

## 内容

arXiv:2606.24892v2 Announce Type: replace-cross
Abstract: Peer review is central to scientific quality control, yet it undervalues papers that later achieve substantial citation impact. While frontier large language models show promise in automating aspects of peer review, they primarily mimic human reviewer preferences rather than predict long-term scientific value. We introduce ReviewGuard, a two-stage framework that aligns LLM-assisted reviews with citation-based estimates of long-term scientific impact rather than contemporaneous reviewer judgments. On our dataset of 19,317 AI/ML papers from OpenReview, ReviewGuard obtains Spearman rho = 0.776 on the top-1,000 most-cited rejected-then-published subset and rho = 0.612 on the full 2,365-paper cohort. On the selected top-1,000 subset, human ratings reach rho = 0.492 and the Expert model reaches rho = 0.681. The descriptive accepted-paper result is rho = 0.427 (GRPO-training overlap; not held out). These results measure retrospective citation alignment. High-impact positives are papers with citations >= 29 in the December 2025 snapshot of the 2,365 rejected-then-published papers (211 papers, 8.9%). Citations are a noisy proxy; the score is an optional editor flag, not a replacement for human judgment.
