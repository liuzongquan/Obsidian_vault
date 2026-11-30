---
title: "The Autocorrelation Blind Spot: Dependence-Aware Inference for Turn-Level Analyses of LLM Conversations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.14414"
tags: ["自相关", "对话评估", "统计推断"]
---

# The Autocorrelation Blind Spot: Dependence-Aware Inference for Turn-Level Analyses of LLM Conversations

分析202段人机对话66个指标的自相关，池化检验下46.2%的显著关联在依赖感知分析中失效。

[阅读原文](https://arxiv.org/abs/2604.14414)

## 内容

arXiv:2604.14414v2 Announce Type: replace
Abstract: Turn-level metrics are widely used to evaluate multi-turn human-LLM conversations, but consecutive turns within a conversation are not statistically independent, and pooled turn-level tests treat them as if they were. We characterize the autocorrelation of 66 turn-level metrics across 202 conversations (11,639 turn pairs; 4 German-speaking users, one of whom contributes 79.1% of the pairs): mean per-conversation lag-1 autocorrelation ranges from -0.393 to 0.922, and the three label series are themselves autocorrelated. Under a dependence-aware procedure that combines a two-series effective-sample-size correction with a conversation-level block bootstrap, 46.2% of the associations that pass pooled Benjamini-Hochberg (BH) screening fail to remain significant (35 of 65 pass at the nominal threshold; BH on the combined values yields 30 discoveries, or 31 after a post hoc extension to 19,999 resamples per test that leaves the 35 unchanged; 36.1% fail under an alternative data construction). In simulations, the pooled test rejects in up to 0.706 of null cases when both series are dependent, while the proposed criterion has a maximum null rejection rate of 0.062 and a mean false discovery proportion under BH of at most 3.9%; with 2,000 resamples, direct BH rarely detects true associations in simulated studies containing only one or two. In our reanalysis of the pre-registered hold-out split, 28.6% of dependence-aware and 9.5% of pooled-only findings met the strict one-series replication criterion in the primary tier. On three public corpora with human labels, pooled and dependence-aware inference largely agree (failure shares 0%, 0%, and 5.3%); on human-annotated counselling dialogues, resampling whole recordings instead of single utterances widens the intervals of the same 24 correlations by a median factor of 1.725. We provide definitions of all 66 metrics and a publication checklist.
