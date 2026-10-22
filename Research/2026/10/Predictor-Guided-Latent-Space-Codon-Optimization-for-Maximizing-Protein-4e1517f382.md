---
title: "Predictor-Guided Latent Space Codon Optimization for Maximizing Protein Expression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.03098"
tags: ["密码子优化", "潜在空间搜索", "mRNA"]
---

# Predictor-Guided Latent Space Codon Optimization for Maximizing Protein Expression

LSCO把密码子优化搬进mRNA语言模型潜在空间做梯度搜索，湿实验抗体数据上表达预测优于生成基线。

[阅读原文](https://arxiv.org/abs/2610.03098)

## 内容

arXiv:2610.03098v2 Announce Type: replace
Abstract: Codon optimization, the process of selecting synonymous codons to improve mRNA translation efficiency and protein expression, is central to therapeutic protein production and mRNA vaccines, yet it remains a hard problem. The design space is discrete and combinatorially large, precluding gradient-based methods, and existing tools rely on heuristic proxies (e.g., Codon Adaptation Index or GC-content) that poorly capture true expression. We introduce Latent-Space Codon Optimization (LSCO), which recasts this discrete problem as a continuous one by mapping sequences into the latent space of a pretrained mRNA language model, enabling efficient gradient-based search. LSCO combines four components: a data-driven expression objective from an uncertainty-aware predictor, a Minimum-Free-Energy regularizer for structural stability, a naturalness prior from a protein-to-codon back-translation model, and constrained decoding for protein fidelity. On a real-world, wet-lab antibody expression dataset, LSCO outperforms simple frequency-based, as well as modern deep generative baselines in predicted expression, while retaining suitable biophysical properties.
