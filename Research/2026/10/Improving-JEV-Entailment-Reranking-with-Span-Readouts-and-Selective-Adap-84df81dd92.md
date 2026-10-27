---
title: "Improving JEV Entailment Reranking with Span Readouts and Selective Adaptation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35654"
tags: ["JEV", "蕴涵重排", "NLI"]
---

# Improving JEV Entailment Reranking with Span Readouts and Selective Adaptation

研究JEV决策模型在跨请求蕴涵重排中的读出与适配选择，发现均值跨度池化与选择性低秩适配可在参数量减半下提升MC11准确率。

[阅读原文](https://arxiv.org/abs/2610.35654)

## 内容

arXiv:2610.35654v1 Announce Type: new
Abstract: JEV decision models pair a language model backbone with a lightweight scoring head to select among natural-language options. Direct selection compares candidate answers within one request, whereas entailment reranking evaluates each candidate in a separate natural language inference (NLI) request over fixed relation options. We examine whether the readout and adaptation choices used for direct selection remain effective for cross-request reranking. We combine a mean-span readout with selective backbone adaptation. Mean-span pooling replaces the option-ending pointer with an average of the contextualized states inside each NLI option, without adding head parameters. Selective adaptation retains low-rank updates in attention and gated DeltaNet projections while removing feed-forward adapters. On MC11, which averages accuracy over eleven reranking configurations from seven sources, selective adaptation improves NeoHorse-1-4B accuracy over the all-module baseline while cutting trainable parameters by more than half, and mean-span pooling yields further consistent gains at the same parameter count.
