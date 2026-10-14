---
title: "Exposure is Optional: Learning Unlike Coordination in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.20251"
tags: ["异类并列", "GPT-2", "组合泛化"]
---

# Exposure is Optional: Learning Unlike Coordination in Language Models

用滤除语料的GPT-2训练证明，异类并列结构无需直接暴露即可由组合能力泛化习得。

[阅读原文](https://arxiv.org/abs/2607.20251)

## 内容

arXiv:2607.20251v2 Announce Type: replace
Abstract: Coordination, a fundamental linguistic structure, remains a subject of intense debate, and its exact nature continues to elude theoretical linguistics. A common view holds that only same-category constituents can be conjoined, which has been challenged by the many grammatical unlike coordinations found in natural language. Treating language models as a computational testbed, we investigate whether the acquisition of unlike coordination requires direct exposure in the training data, or whether it can emerge organically from general compositional abilities. Using Filtered-Corpus Training (FiCT), we train GPT-2 models on corpora from which all instances of unlike coordination have been removed. We find that direct exposure is not necessary: models trained on filtered data successfully generalize to unlike coordination, achieving perplexity and grammaticality judgments comparable to models trained on unfiltered text. Furthermore, our analyses of internal representations indicate that language models process unlike coordination by treating the conjoined elements as belonging to similar structural categories or through a mechanism akin to deletion, both of which appear learnable from exposure to alike coordination alone.
