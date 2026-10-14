---
title: "Retrieval Disagreement as a Signal: Diagnosing and Steering Multilingual Dense Embedders"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18526"
tags: ["多语言检索", "稠密嵌入", "分歧引导"]
---

# Retrieval Disagreement as a Signal: Diagnosing and Steering Multilingual Dense Embedders

发现同一问题不同语言检索结果分歧，提出分歧引导转向减少同语言拥挤并保持召回。

[阅读原文](https://arxiv.org/abs/2610.18526)

## 内容

arXiv:2610.18526v1 Announce Type: new
Abstract: Multilingual dense retrievers place all languages in one shared space so that a question finds relevant documents, regardless of which language they are written in. We show that the same question, asked in different languages, retrieves substantially different documents, and this disagreement is not because of weak language understanding. Each language performs well on its own and ranks candidates consistently with the other languages; divergence appears only when languages share an index. We trace the mechanism: each language keeps its own ranking, but in the shared index, its correct answers are pushed far down, buried under non-relevant documents that are either in the query's own language or in English, depending on the model. We introduce disagreement-guided steering: for each language, we contrast the documents that other languages agree on for a question against those that language retrieves idiosyncratically, and take the difference of their representations as a language-specific direction, added to that language's queries at inference. Against baselines of language-mean removal, subspace removal, and per-language rotation, it most strongly reduces same-language crowding while remaining competitive on recall, trading off against mean removal, which better preserves ranking quality.
