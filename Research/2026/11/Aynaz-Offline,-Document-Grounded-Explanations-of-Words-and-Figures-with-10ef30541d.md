---
title: "Aynaz: Offline, Document-Grounded Explanations of Words and Figures with Small Local Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36934"
tags: ["Aynaz", "Qwen3-4B", "离线文档"]
---

# Aynaz: Offline, Document-Grounded Explanations of Words and Figures with Small Local Language Models

Aynaz用本地4位量化的Qwen3-4B与Qwen3-VL-4B解释文档中的多义词与插图，多义判定正确97.8%，单消费级GPU首字延迟249ms。

[阅读原文](https://arxiv.org/abs/2611.36934)

## 内容

arXiv:2611.36934v1 Announce Type: new
Abstract: Readers of technical documents often meet words whose meaning depends on the field (kernel, moment or resistance mean different things in a physics paper, a statistics paper and a clinical study) and figures that are hard to read. A common alternative is to upload the document to a cloud chat assistant, at the cost of network access, usage quota and, for confidential documents, privacy. We present Aynaz, a free desktop reader that explains a selected word the way the surrounding document uses it, with a meaning, an example and a small diagram, and explains a figure the reader draws a box around. Everything runs locally: Qwen3-4B for text and Qwen3-VL-4B for figures, both 4-bit (Q4\_K\_M) quantised and served by llama.cpp, with a compact context packet, BM25 retrieval and schema-constrained decoding. On 131 cases built around words with several meanings across 8 fields, scored by a larger model, Aynaz picks the document's sense in 91 of 93 polysemous cases (97.8%, 95% CI [92.5, 99.4]); its first words appear after a median of 249 ms and the full answer after 1018 ms on one consumer GPU. All 28 figure explanations were judged correct in context (95% CI lower bound 87.9%). In two evaluation runs the answers were identical, while the judge's verdicts moved in 24 of 131 cases when its server configuration changed.
