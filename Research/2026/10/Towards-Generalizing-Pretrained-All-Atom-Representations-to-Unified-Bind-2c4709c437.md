---
title: "Towards Generalizing Pretrained All-Atom Representations to Unified Binder Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37994"
tags: ["PairFuse", "全原子表示", "绑定剂设计"]
---

# Towards Generalizing Pretrained All-Atom Representations to Unified Binder Design

用轻量层间适配器把预训练全原子表示融入几何潜扩散模型，在抗体、多肽、小分子绑定剂设计上均更优。

[阅读原文](https://arxiv.org/abs/2610.37994)

## 内容

arXiv:2610.37994v1 Announce Type: cross
Abstract: PairFormer-based all-atom models demonstrate strong capabilities in biomolecular binder design. However, existing methods often use all-atom representations for modality-specific binder design, such as protein and peptide design. In contrast, recent geometric latent diffusion models pursue unified binder design by representing molecular blocks from different modalities in a shared latent space. These complementary strengths motivate us to investigate how to generalize the use of pretrained all-atom representations to unified binder design. We introduce PairFuse, a parameter-efficient method that enables this generalization through representation fusion. Specifically, we use lightweight layerwise adapters to integrate pretrained all-atom representations into an independently pretrained geometric latent diffusion model. Our adapters integrate pretrained all-atom representations through two mechanisms: enriching the diffusion model's molecular block features and incorporating pairwise structural information into the geometric diffusion model's denoiser. Theoretically, we prove that the augmented denoiser preserves geometry and pairwise attention fusion provides additional attention expressivity beyond feature-only fusion. Experimentally, across antibody, peptide, and small molecule binder-design benchmarks, PairFuse achieves stronger performance than the pretrained diffusion model and existing representation-fusion baselines.
