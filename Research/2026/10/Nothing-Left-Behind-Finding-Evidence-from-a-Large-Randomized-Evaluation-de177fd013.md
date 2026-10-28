---
title: "Nothing Left Behind: Finding Evidence from a Large Randomized Evaluation Corpus"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36910"
tags: ["证据检索", "系统综述", "嵌入检索"]
---

# Nothing Left Behind: Finding Evidence from a Large Randomized Evaluation Corpus

在7354项随机试验语料上比较标签检索与嵌入检索加LLM过滤，新方法找到92%证据，标签检索仅45%。

[阅读原文](https://arxiv.org/abs/2610.36910)

## 内容

arXiv:2610.36910v1 Announce Type: new
Abstract: Many AI systems need to find every relevant items in a large collection and then organize what they found. The standard way to do this is to tag each item with labels from a curated vocabulary and search on those labels. Those labels are useful for organizing results, but searching on them misses items that do not fit a label and returns too much when labels are broad. We compare this approach with an embedding-based approach: find candidates by meaning using text embeddings, then have a language model keep only the relevant ones. In a corpus of 7,354 randomized trials, label search found 45% of the evidence a systematic review would include, while the new approach found 92%, at a cost per query that rises with search depth. These results support a two-stage architecture that combines broad candidate retrieval with query-specific evidence filtering.
