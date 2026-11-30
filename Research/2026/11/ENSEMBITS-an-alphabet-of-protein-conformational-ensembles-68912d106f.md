---
title: "ENSEMBITS: an alphabet of protein conformational ensembles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13789"
tags: ["ENSEMBITS", "蛋白构象", "分词器"]
---

# ENSEMBITS: an alphabet of protein conformational ensembles

提出首个蛋白构象系综分词器ENSEMBITS，每位点单token并提升RMSF预测。

[阅读原文](https://arxiv.org/abs/2605.13789)

## 内容

arXiv:2605.13789v3 Announce Type: replace-cross
Abstract: Protein structure tokenizers (PSTs) are workhorses in protein language modeling, function prediction, and evolutionary analysis. However, existing PSTs encode local geometry of static structures and miss the correlated motions and alternative conformational states revealed by protein ensembles. Here we introduce ENSEMBITS, the first learned tokenizer that maps a conformational ensemble to a single token per residue. ENSEMBITS addresses challenges inherent to tokenizing dynamics: deriving informative geometric descriptors across conformations, permutation-invariant encoding of variable-size ensembles, and conquering sparsity in dynamics data. Trained with a Residual VQ-VAE using a frame distillation objective on a large molecular dynamics corpus, ENSEMBITS outperforms all tokenizer baselines on RMSF prediction and leads a token-conditioned ANOVA test on per-residue motion amplitude. On EC, GO, binding site/affinity prediction and zero-shot mutation effect prediction ENSEMBITS is competitive with existing static tokenizers despite using far less pretraining data than ESM3 and AminoAseed. The distillation objective enables ENSEMBITS to predict dynamics tokens from a single predicted structure, alleviating dynamics data sparsity. As the field moves from static structure prediction toward ensemble generation, ENSEMBITS offers the discrete vocabulary needed to bring dynamics into protein language modeling. Our code is available at: https://github.com/OliverLaboratory/Ensembits.
