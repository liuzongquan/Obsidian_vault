---
title: "Mostly Reading: What Open-Book Scores Measure in Document-Level LoRA Adapters"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31017"
tags: ["LoRA适配器", "文档级", "开卷评测"]
---

# Mostly Reading: What Open-Book Scores Measure in Document-Level LoRA Adapters

论文发现文档级 LoRA 适配器的开卷得分主要反映通用阅读行为而非知识记忆。

[阅读原文](https://arxiv.org/abs/2610.31017)

## 内容

arXiv:2610.31017v1 Announce Type: new
Abstract: Single-document LoRA adapters have been proposed as units of knowledge to be merged and retrieved; yet open-book scoring, with the document in the prompt, can credit a document's own adapter (its specialist) for reading that document as readily as for holding it. Training one adapter for each of 150 Wikipedia articles on Llama-3.1-8B-Instruct, we find that open-book scores mostly measure a reading behaviour every adapter shares: a random adapter trained on another document recovers 82 % of the specialist's open-book advantage over the base model but only 2 % of its advantage on a cloze probe that asks for the same document's facts without providing the source text, a share we cannot distinguish from zero. Content does reach the weights, since the specialists beat the base model in cloze recall by 0.094, and the geometry of their updates follows the documents they read; yet, in a test of 30 queries, adapters chosen by weight-space proximity or text embedding are not distinguishable from random ones on either probe, although that test cannot exclude an advantage of about four fifths of what a query's own adapter gains over a random one. At 16 documents or more, correctly scaled merges recover 87 % to 89 % of the specialists' open-book advantage but only 12 % to 16 % of their cloze advantage, with intervals that run from below zero to at most 32 %, against 94 % for joint training.We also report four silent errors, each of which produced a clean, wrong result.
