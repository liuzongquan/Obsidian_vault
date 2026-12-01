---
title: "Cross Lingual Abstractive Summarization for Marathi"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.38267"
tags: ["马拉地语", "跨语言摘要", "IndicTrans2"]
---

# Cross Lingual Abstractive Summarization for Marathi

由MahaSum语料构建跨语言数据微调IndicTrans2，在马拉地语到英语摘要上优于IndicBART与mBART-50基线。

[阅读原文](https://arxiv.org/abs/2610.38267)

## 内容

arXiv:2610.38267v2 Announce Type: replace-cross
Abstract: Text summarization is an important task for advancing natural language processing (NLP) research and applications in Indic languages. Despite progress in extractive and abstractive summarization, both monolingual summarization (MS) and cross-lingual summarization (CLS) remain relatively underexplored for these languages. Recent advances in Transformer architectures, pretrained language models (PLMs), and dataset availability offer new opportunities to address this gap. In this work, we construct cross-lingual training data from the monolingual Marathi MahaSum corpus and combine it with the smaller cross-lingual PMIndiaSum dataset to fine-tune IndicTrans2, an Indic neural machine translation model. We evaluate the resulting models using ROUGE, chrF and chrF++ metrics, focusing primarily on Marathi-to-English summarization due to computational constraints. We also discuss the applicability of our approach to the English-to-Marathi direction. Our experiments demonstrate that leveraging a pretrained translation model yields substantially better summarization performance than the IndicBART and mBART-50 based baselines reported in previous work on cross-lingual summarization.
