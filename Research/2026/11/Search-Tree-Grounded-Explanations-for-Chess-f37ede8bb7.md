---
title: "Search-Tree-Grounded Explanations for Chess"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36459"
tags: ["TRACE-Chess", "国际象棋", "搜索解释"]
---

# Search-Tree-Grounded Explanations for Chess

提出TRACE-Chess，用引擎搜索树证据增强LLM棋局解释，递归生成提升评分。

[阅读原文](https://arxiv.org/abs/2611.36459)

## 内容

arXiv:2611.36459v1 Announce Type: cross
Abstract: Chess engines reliably identify strong moves but provide limited natural-language justification, whereas large language models (LLMs) communicate fluently but remain unreliable at chess search. We present TRACE-Chess, a training-free framework that separates search-based evidence discovery from explanation generation. Given a chess position, a chess engine constructs a search tree, which is augmented with human-plausible alternatives and reduced to a compact subgraph containing supporting and contrastive evidence. An LLM then transforms this evidence into an explanation through either recursive bottom-up aggregation or a lower-cost single-call approximation. We evaluate TRACE-Chess on a stratified benchmark of 100 Lichess puzzles using human assessment and LLM-as-a-judge evaluation. Relative to a position-only baseline, recursive generation improves aggregate human and LLM-as-a-judge scores by 6.6% and 12%, respectively. The single-call strategy achieves smaller gains but reduces token consumption by approximately 85%. These results show that structured engine search evidence can improve the accuracy and overall quality of LLM-generated chess explanations without additional training.
