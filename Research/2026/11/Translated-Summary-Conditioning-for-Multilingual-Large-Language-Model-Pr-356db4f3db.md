---
title: "Translated Summary Conditioning for Multilingual Large Language Model Pretraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35466"
tags: ["TSC", "多语言预训练", "翻译摘要"]
---

# Translated Summary Conditioning for Multilingual Large Language Model Pretraining

提出翻译摘要条件化（TSC）预训练数据构造法，为每篇英文文档生成并翻译一句摘要前置，仅增4.2-22.4%语料。

[阅读原文](https://arxiv.org/abs/2611.35466)

## 内容

arXiv:2611.35466v1 Announce Type: new
Abstract: Machine-translated data is widely used to compensate for the scarcity of the pretraining data of non-English large language models, yet it remains unclear what text should be translated and how it should be combined with non-translated data. We propose Translated Summary Conditioning (TSC), a simple pretraining data construction method that generates a one-sentence summary for each English document using an LLM, translates the summary into a target language, and prepends it to its English source document. This turns an English corpus into bilingual training examples, in which each non-English summary describes the English document that follows, while increasing the corpus size by only 4.2--22.4\%. We pretrain 1.3B-parameter models from scratch on five typologically diverse languages: French, Japanese, Hindi, Bengali, and Swahili. Each is compared with a baseline trained on the same English and native non-English documents without prepended summaries. TSC improves average non-English performance for all five languages, with average gains of up to 8.52 points for Japanese on our evaluation tasks, while English performance remains largely unchanged.
