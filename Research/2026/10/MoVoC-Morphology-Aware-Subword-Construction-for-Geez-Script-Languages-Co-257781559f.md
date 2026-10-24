---
title: "MoVoC: Morphology-Aware Subword Construction for Geez Script Languages Corrected version"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.08812"
tags: ["MoVoC-Tok", "吉兹文字", "形态分词"]
---

# MoVoC: Morphology-Aware Subword Construction for Geez Script Languages Corrected version

提出形态感知子词构建MoVoC-Tok，为4种吉兹文字语言发布词素标注数据，形态边界精度优于BPE。

[阅读原文](https://arxiv.org/abs/2509.08812)

## 内容

arXiv:2509.08812v2 Announce Type: replace
Abstract: Subword-based tokenization methods often fail to preserve morphological boundaries, a limitation especially pronounced in low-resource, morphologically complex languages such as those written in the Ge'ez script. To address this, we present Morpheme-aware Subword Vocabulary Construction (MoVoC) and train MoVoC-Tok, a tokenizer that integrates supervised morphological analysis into the subword vocabulary. This hybrid segmentation approach combines morpheme-based and Byte Pair Encoding (BPE) tokens to preserve morphological integrity while maintaining lexical meaning. To tackle resource scarcity, we release morpheme-annotated data for four Ge'ez script languages (169,806 records) and a morpheme-aware vocabulary for two of them. Scoring every comparison on words held out from the morpheme resource that constrains the MoVoC-Tok applied to that language, MoVoC-Tok has the highest MorphScore in three of four languages and the highest morpheme boundary precision in two of four, with its largest and most clearly resolved gains on Tigre, a language it was not trained on and to which it is applied cross-lingually. The machine translation results reported in the published version are withdrawn. Data, tokenizers and evaluation code are publicly available.
