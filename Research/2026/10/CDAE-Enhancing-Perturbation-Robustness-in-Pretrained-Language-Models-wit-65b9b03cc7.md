---
title: "CDAE: Enhancing Perturbation Robustness in Pretrained Language Models with Contrastive Denoising"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.28236"
tags: ["CDAE", "对比去噪", "嵌入鲁棒性"]
---

# CDAE: Enhancing Perturbation Robustness in Pretrained Language Models with Contrastive Denoising

提出轻量对比去噪自编码器CDAE，联合对比与重构目标精炼BERT句嵌入，在同义词替换、掩码等扰动下相似度保持更优。

[阅读原文](https://arxiv.org/abs/2607.28236)

## 内容

arXiv:2607.28236v2 Announce Type: replace-cross
Abstract: Pre-trained language models have significantly improved sentence representation learning, yet their embeddings remain sensitive to textual perturbations such as synonym substitution, masking, and word dropout. This work proposes a lightweight Contrastive Denoising Autoencoder (CDAE) that refines pre-trained BERT embeddings by jointly optimizing contrastive and reconstruction objectives to learn perturbation-invariant representations. We evaluate the proposed framework under multiple perturbation strategies and strengths, and compare it against the original BERT embeddings and SimCSE. Experimental results show that CDAE consistently preserves higher embedding similarity under perturbation, with the gap widening as the perturbation strength increases, highlighting perturbation-invariant learning as a promising direction for improving the stability of sentence embeddings. The source code is publicly available at: https://github.com/ComputationIASBS/CDAE
