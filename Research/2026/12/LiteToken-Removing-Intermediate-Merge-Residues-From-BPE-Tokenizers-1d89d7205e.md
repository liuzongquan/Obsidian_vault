---
title: "LiteToken: Removing Intermediate Merge Residues From BPE Tokenizers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04706"
tags: ["BPE分词", "残差词元", "鲁棒性"]
---

# LiteToken: Removing Intermediate Merge Residues From BPE Tokenizers

提出LiteToken移除BPE中间合并残差词元，减少碎片与参数并提升对噪声拼写鲁棒性。

[阅读原文](https://arxiv.org/abs/2602.04706)

## 内容

arXiv:2602.04706v2 Announce Type: replace
Abstract: Tokenization is fundamental to how language models represent and process text, yet the behavior of widely used BPE tokenizers has received far less study than model architectures and training. In this paper, we investigate intermediate merge residues in BPE vocabularies: tokens that are frequent during merge learning so that retained in the final vocabulary, but are mostly further merged and rarely emitted when tokenizing the corpus during tokenizer usage. Such low-frequency tokens not only waste vocabulary capacity but also increase vulnerability to adversarial or atypical inputs. We present a systematic empirical characterization of this phenomenon across commonly used tokenizers and introduce LiteToken, a simple method for removing residue tokens. Because the affected tokens are rarely used, pretrained models can often accommodate the modified tokenizer without additional fine-tuning. Experiments show that LiteToken reduces token fragmentation, reduces parameters, and improves robustness to noisy or misspelled inputs, while preserving overall performance.
