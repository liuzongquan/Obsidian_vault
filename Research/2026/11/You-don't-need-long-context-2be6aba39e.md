---
title: "You don't need long context"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05306"
tags: ["上下文压缩", "长上下文", "SSSM"]
---

# You don't need long context

发现前沿开源模型后续token生成成本可达7倍，频繁压缩维持短上下文几乎不损精度，质疑长上下文模型的必要性。

[阅读原文](https://arxiv.org/abs/2611.05306)

## 内容

arXiv:2611.05306v1 Announce Type: new
Abstract: Later tokens are costlier to generate than earlier tokens. On frontier open weight models, the disparity in cost may rise to as much as 7x. Through frequent compaction, we show across a broad range of long-horizon and long-input tasks that frontier language models sacrifice little to no task accuracy when maintaining short contexts. We further demonstrate that LLM performance does not collapse on long-horizon software engineering tasks even when taking at most one action per context, and based on that we outline the concept of semantic state space models (SSSMs). Our findings question the need for long-context language models.
