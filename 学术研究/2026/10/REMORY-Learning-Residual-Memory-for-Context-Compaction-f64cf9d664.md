---
title: "REMORY: Learning Residual Memory for Context Compaction"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11287"
tags: ["REMORY", "上下文压缩", "记忆token"]
---

# REMORY: Learning Residual Memory for Context Compaction

提出REMORY用残差软记忆token补足摘要，仅用5.2%输入位置逼近全上下文联合得分。

[阅读原文](https://arxiv.org/abs/2610.11287)

## 内容

arXiv:2610.11287v1 Announce Type: cross
Abstract: Long-horizon agents compact their history to continue within a finite context window, but a textual summary alone may not support every subsequent decision. We introduce REMORY, a neural memory network that supplements the summary with a bounded sequence of soft memory tokens. Given the history and summary, the network learns to generate tokens that help a frozen LLM approximate the continuation it would produce with the full history. The tokens are conditioned on the summary and appended after it, forming an analogue of a residual connection along the sequence dimension. On SummHay, REMORY improves source attribution at nearly unchanged insight coverage and approaches the full-context joint score using only 5.2% of the input positions. Across long-horizon agent benchmarks, Qwen3.8-27B and GLM-5.3-Flash show consistent gains with residual memory. Both models also exhibit substantially fewer repeated tool outputs and tool errors on BrowseComp and Terminal-Bench 2.1.
