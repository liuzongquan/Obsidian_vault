---
title: "Family Matters: Language Transfer and Merging for Adapting Small LLMs to Faroese"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.00810"
tags: ["法罗语", "语言迁移", "模型合并"]
---

# Family Matters: Language Transfer and Merging for Adapting Small LLMs to Faroese

研究小模型适配法罗语，全量微调下模型合并优于多语言预训练，并构建两个探针基准。

[阅读原文](https://arxiv.org/abs/2510.00810)

## 内容

arXiv:2510.00810v3 Announce Type: replace
Abstract: In this paper, we investigate strategies for adapting small language models to Faroese, a low-resource North Germanic language. Starting from English-pretrained models, we first continue pre-training on other Scandinavian languages, either individually or combined via model merging or multilingual pre-training, before fine-tuning on Faroese. To address the lack of existing Faroese evaluation resources, we construct two new minimal-pair probing benchmarks, one for linguistic acceptability and one for text comprehension, and complement them with human evaluations conducted by native Faroese linguists. Our results show that transfer from related languages improves language modeling and linguistic acceptability, while gains on comprehension probes are inconsistent across model sizes and tuning methods. Icelandic is the strongest single source language for linguistic acceptability, but no single language is reliably best for comprehension. Under full fine-tuning, merging improves on the best single source language in perplexity, outperforms joint multilingual pre-training, and gives the best comprehension scores. With LoRA however, joint multilingual pre-training is the stronger initialization.
