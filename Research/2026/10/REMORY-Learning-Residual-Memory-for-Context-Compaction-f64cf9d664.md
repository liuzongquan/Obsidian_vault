---
title: "REMORY: Learning Residual Memory for Context Compaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11287"
tags: ["上下文压缩", "残差记忆", "REMORY"]
---

# REMORY: Learning Residual Memory for Context Compaction

提出REMORY，用有界软记忆token补充摘要，SummHay仅用5.2%输入位置接近全上下文。

[阅读原文](https://arxiv.org/abs/2610.11287)

## 内容

arXiv:2610.11287v2 Announce Type: replace-cross
Abstract: Long-horizon agents compact their history to continue within a finite context window, but a textual summary alone may not support every subsequent decision. We introduce REMORY, a neural memory network that supplements the summary with a bounded sequence of soft memory tokens. Given the history and summary, the network learns to generate tokens that help a frozen LLM approximate the continuation it would produce with the full history. The tokens are conditioned on the summary and appended after it, forming an analogue of a residual connection along the sequence dimension. On SummHay, REMORY improves source attribution at nearly unchanged insight coverage and approaches the full-context joint score using only 5.2% of the input positions. Across long-horizon agent benchmarks, Qwen3.8-27B and GLM-5.3-Flash show consistent gains with residual memory. Both models also exhibit substantially fewer repeated tool outputs and tool errors on BrowseComp and Terminal-Bench 2.1.
