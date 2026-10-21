---
title: "Modal Sense Disambiguation in Language Models: The Role of Context, Training Domain, and Input Frequency"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25816"
tags: ["情态语义", "语境消歧", "语言模型"]
---

# Modal Sense Disambiguation in Language Models: The Role of Context, Training Domain, and Input Frequency

评测七个语言模型对情态词语义消歧，发现大模型能利用上下文，小模型和儿童语料模型缺乏一致敏感性。

[阅读原文](https://arxiv.org/abs/2610.25816)

## 内容

arXiv:2610.25816v1 Announce Type: new
Abstract: Modals such as may and must can take on different senses depending on discourse context, alternating between root interpretations (e.g., permission, obligation) and epistemic interpretations (e.g., knowledge, belief). While modals are known to be notoriously difficult for children to acquire, limited research exists on whether language models (LMs) can reliably distinguish between different modal senses. We evaluate seven LMs that vary in architecture, size, and training data type using vector-based similarity and surprisal measures across four datasets. Specifically, we investigate whether LMs can leverage contextual information to disambiguate modal senses and whether their performance reflects the distribution of modal senses in their training data. We show that larger LMs trained on diverse text successfully leverage additional contextual information when available. In the absence of context, they tend to favor the dominant sense based on corpus statistics. Smaller developmentally plausible LMs, including those trained on child-directed language (CDL), fail to show consistent sensitivity to modal sense distinctions and do not benefit from context to the same degree.
