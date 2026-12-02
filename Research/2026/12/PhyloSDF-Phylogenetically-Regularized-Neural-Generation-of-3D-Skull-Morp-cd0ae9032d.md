---
title: "PhyloSDF: Phylogenetically-Regularized Neural Generation of 3D Skull Morphology via Residual Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.25371"
tags: ["PhyloSDF", "系统发育先验", "3D头骨生成"]
---

# PhyloSDF: Phylogenetically-Regularized Neural Generation of 3D Skull Morphology via Residual Flow Matching

将系统发育正则化DeepSDF与残差流匹配结合，少样本生成多物种3D头骨形态。

[阅读原文](https://arxiv.org/abs/2604.25371)

## 内容

arXiv:2604.25371v3 Announce Type: replace-cross
Abstract: Generating complete 3D skulls from a few scans per species requires a model that shares information across species while retaining their morphological differences. We present PhyloSDF, which integrates a phylogenetically regularized DeepSDF representation with Residual Conditional Flow Matching (Residual CFM). Each latent code is decomposed into an empirical species centroid and a residual; a shared flow learns residual variation pooled across species. We evaluate the model on 100 micro-CT skulls of Darwin's Finches and relatives across 24 species, with 2--7 scans per species. Among samplers sharing a fixed tree-trained representation, Residual CFM achieves the lowest mean species-mixture MMD-CD over three seeds ($1.175\times10^{-3}$, versus $1.198\times10^{-3}$ for empirical residual sampling and $1.408\times10^{-3}$ for a per-species Gaussian mixture). Empirical residual sampling performs better in one seed. Complementary proximity diagnostics place one of 300 outputs within the decoded-training-copy distance range. As a biological check, a separate proxy-based morphometric audit with automated cranial measurements finds agreement in species-level proportions (median correlation 0.98), and generated skulls follow an orbit-curvature rule not used in training (median error 5.8\%, against 5.3\% for raw scans). Dated-tree neighbours improve centroid prediction for withheld species over the global mean; fitted codes allow extension when scans become available. In four focal species, generated skulls retain 47--61\% of real within-species mesh diversity. Altogether, PhyloSDF offers a practical way to generate and explore 3D skull morphology when specimens are scarce.
