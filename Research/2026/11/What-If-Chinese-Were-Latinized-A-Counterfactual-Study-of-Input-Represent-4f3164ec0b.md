---
title: "What If Chinese Were Latinized? A Counterfactual Study of Input Representation, Tokenization, and Language Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32525"
tags: ["拼音化", "分词", "语言建模"]
---

# What If Chinese Were Latinized? A Counterfactual Study of Input Representation, Tokenization, and Language Modeling

将中文转拼音并训练分词器与Llama模型，发现拼音表示在困惑度和ZhoBLiMP上更差。

[阅读原文](https://arxiv.org/abs/2611.32525)

## 内容

arXiv:2611.32525v1 Announce Type: new
Abstract: If Chinese had been Latinized, as the Latinxua Sin Wenz movement proposed, what would it have meant for Chinese NLP? Homophones and tone marking complicate the answer. We convert Chinese corpora to syllable-separated Pinyin and train superBPE tokenizers from scratch. The resulting Pinyin vocabularies not only exhibit expected homophone collisions, but also show approximately 10% higher fertility than characters. An alternative BPE configuration changes the relative fertility of the two representations. We further pretrain Llama-style models on Chinese characters and Pinyin. The Pinyin models perform worse on per-character perplexity, homophone disambiguation, and overall ZhoBLiMP minimal-pair accuracy. An exploratory phonological probe yields near-chance performance for both representations. The broader implication is that written input representations are not merely neutral encodings. Choices for representations affect language modeling and their downstream performances. Latinization never actually happened for Chinese, but other languages did, such as Hangul and Latin script replaced character in Korean and Vietnamese; the cost we measure is a guide to where modeling effort for those languages should concentrate.
