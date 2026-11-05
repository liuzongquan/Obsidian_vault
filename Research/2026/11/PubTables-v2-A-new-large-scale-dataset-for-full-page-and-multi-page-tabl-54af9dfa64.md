---
title: "PubTables-v2: A new large-scale dataset for full-page and multi-page table extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.10888"
tags: ["PubTables-v2", "表格抽取", "多页基准"]
---

# PubTables-v2: A new large-scale dataset for full-page and multi-page table extraction

发布大规模表格抽取数据集PubTables-v2，首次支持多页全文表格抽取并对比前沿模型与小模型差距。

[阅读原文](https://arxiv.org/abs/2512.10888)

## 内容

arXiv:2512.10888v4 Announce Type: replace
Abstract: Table extraction (TE) is a key challenge in document understanding. Traditional approaches detect tables first, then recognize their structure. Recently, interest has surged in developing methods, such as vision-language models (VLMs), to extract tables directly in their full page or document context. However, a lack of annotated data has made progress difficult to demonstrate. To address this, we create a new large-scale dataset, PubTables-v2. PubTables-v2 unifies TE across various levels of surrounding context and, notably, is the first benchmark for multi-page TE. Our evaluations reveal that while current frontier models strongly outperform ($+0.354\ \textrm{GriTS}\_\textrm{Con}$) small models on the most complex task (full-document multi-page TE), this gap can be closed or even reversed ($-0.056\ \textrm{GriTS}\_\textrm{Con}$) on narrower tasks (cropped table extraction) with targeted training. Data is available at https://huggingface.co/datasets/kensho/PubTables-v2.
