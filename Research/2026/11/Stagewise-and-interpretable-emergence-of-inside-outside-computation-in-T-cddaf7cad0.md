---
title: "Stagewise and interpretable emergence of inside-outside computation in Transformer-based language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14221"
tags: ["inside-outside", "句法解析", "学习动力学"]
---

# Stagewise and interpretable emergence of inside-outside computation in Transformer-based language models

在合成上下文无关文法上分析学习动态，解析出可计算的损失阶段，展示inside-outside计算分层涌现。

[阅读原文](https://arxiv.org/abs/2611.14221)

## 内容

arXiv:2611.14221v1 Announce Type: new
Abstract: Variability in syntactic structure and parsing ambiguity are fundamental aspects of natural language which modern LLMs have to learn to deal with proficiently. Previous "post-mortem" studies have shown that fully trained Transformers indeed approximate canonical parsing algorithms such as inside-outside, but little is established theoretically about how this is actually learned. Here, we make a first step towards addressing this by studying the learning dynamics in synthetic context-free grammars with variable parse tree topology. The stagewise learning curves are fully interpretable, in the sense that all of the loss stages a) can be computed analytically, and b) can be clearly associated to the representation of a hidden latent tree variable, which allows to lift ambiguity and utilize information from wider contexts. By probing representations, we visualize the emergence of inside-outside computation across depth and during training: while during early stages local (bigram/trigram) information is used and involves only a few initial layers, gradually the Transformer develops an encoder-decoder structure where the most abstract latent information is encoded in the middle, and the latter half of the network is used to progressively refine the final token prediction. This organization of computation is reminiscent of findings in real-world LLMs, and importantly applies here to a synthetic model which allows full analytical control of the data statistics, thus opening the door to theoretical progress.
