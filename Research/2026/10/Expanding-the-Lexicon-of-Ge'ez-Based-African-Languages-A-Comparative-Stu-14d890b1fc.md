---
title: "Expanding the Lexicon of Ge'ez Based African Languages: A Comparative Study of Amharic and Tigrinya"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.15209"
tags: ["VEXMLM", "阿姆哈拉语", "提格里尼亚语"]
---

# Expanding the Lexicon of Ge'ez Based African Languages: A Comparative Study of Amharic and Tigrinya

发布VEXMLM，为XLM-R扩展吉兹文字词表，改善阿姆哈拉语和提格里尼亚语分词效率。

[阅读原文](https://arxiv.org/abs/2607.15209)

## 内容

arXiv:2607.15209v4 Announce Type: replace
Abstract: Multilingual pre-trained language models such as XLM-R perform well for major languages but struggle with low-resource Ge'ez-script languages, largely because Latin-script-centric tokenizers split their words into many subwords. We introduce VEXMLM, a vocabulary-extended variant of XLM-R targeting Amharic and Tigrinya. We train language-specific SentencePiece tokenizers on monolingual corpora, extend XLM-R's vocabulary with 30k Ge'ez-script subwords, and initialize each new embedding to the mean of the pretrained embeddings. VEXMLM undergoes two-stage training: (1) continued masked language modeling on the monolingual corpora and (2) supervised fine-tuning on question answering and named entity recognition (Amharic and Tigrinya) and sentiment analysis (Amharic). VEXMLM lowers tokenizer fertility below that of XLM-R and Glot500 on both languages, by 28.0% (Amharic) and 45.9% (Tigrinya) relative to XLM-R. Downstream, it modestly improves named entity recognition over XLM-R, scores below XLM-R on extractive question answering, and is comparable on sentiment analysis. An ablation on Tigrinya NER shows that vocabulary expansion alone lowers accuracy on out-of-vocabulary words (words that XLM-R's tokenizer cannot represent or splits into more pieces than the expanded tokenizer), and that continued pretraining is required for the expanded model to exceed the baseline. Vocabulary expansion thus makes Ge'ez-script tokenization substantially more efficient, while its downstream benefit depends on the task and on adapting the new embeddings through continued pretraining. Resources: GitHub repository | Hugging Face model.
