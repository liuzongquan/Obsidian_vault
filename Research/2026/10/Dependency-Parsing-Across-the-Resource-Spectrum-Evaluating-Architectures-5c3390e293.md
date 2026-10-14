---
title: "Dependency Parsing Across the Resource Spectrum: Evaluating Architectures on High and Low-Resource Languages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.02608"
tags: ["依存句法分析", "低资源语言", "Biaffine LSTM"]
---

# Dependency Parsing Across the Resource Spectrum: Evaluating Architectures on High and Low-Resource Languages

比较四种依存句法解析器在12种语言上的表现，发现Biaffine LSTM在低资源场景持续优于Transformer，资源增加后Transformer优势恢复。

[阅读原文](https://arxiv.org/abs/2605.02608)

## 内容

arXiv:2605.02608v3 Announce Type: replace-cross
Abstract: Transformer-based models achieve state-of-the-art dependency parsing for high-resource languages, yet their advantage over simpler architectures in low-resource settings remains poorly understood. We evaluate four parsers---the Biaffine LSTM, Stack-Pointer Network, AfroXLMR-large, and RemBERT---across twelve typologically diverse languages, with a focus on low-resource African languages. We find that the Biaffine LSTM consistently outperforms transformer models in low-resource regimes, with transformers recovering their advantage as training data increases. The crossover falls within a resource range typical of treebanks for under-resourced languages. Morphological complexity (measured via MATTR) emerges as a significant secondary predictor of transformers' relative disadvantage after controlling for corpus size. These results indicate that the Biaffine LSTM may be better suited for syntactic tool development in low-resource regimes until sufficient annotated data is available to leverage the representational capacity of pre-trained transformers.
