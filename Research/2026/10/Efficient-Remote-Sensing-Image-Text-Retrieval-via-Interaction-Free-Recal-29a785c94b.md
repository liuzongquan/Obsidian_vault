---
title: "Efficient Remote Sensing Image-Text Retrieval via Interaction-Free Recall and Text-Guided Reranking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36756"
tags: ["遥感检索", "图文检索", "BTIB"]
---

# Efficient Remote Sensing Image-Text Retrieval via Interaction-Free Recall and Text-Guided Reranking

提出先快后精遥感图文检索框架，用无交互多粒度召回和文本引导重排提升效率。

[阅读原文](https://arxiv.org/abs/2610.36756)

## 内容

arXiv:2610.36756v1 Announce Type: new
Abstract: Remote sensing (RS) image-text retrieval plays a critical role in understanding massive RS imagery. However, the dense multi-object distribution and complex backgrounds in RS imagery make it difficult to simultaneously achieve fine-grained cross-modal alignment and efficient retrieval. Existing methods either rely on complex cross-modal interactions that lead to low retrieval efficiency, or depend on large-scale vision-language adaptation, which requires massive data and computational resources. To address these issues, we develop a fast-then-fine (FTF) retrieval framework centered on interaction-free multi-granular recall and parameter-free text-guided cross-modal reranking with the Balanced Text-guided Interaction Block (BTIB). Specifically, interaction-free multi-granular recall pre-computes gallery embeddings and matches them with the corresponding query embedding without full-gallery token-level text-image interaction, while text-guided cross-modal reranking with BTIB refines local semantic correspondence within the top-K candidate set. Furthermore, an inter- and intra-modal loss is designed to jointly optimize cross-modal alignment across multi-granular representations. Extensive experiments on public benchmarks demonstrate that the FTF achieves competitive retrieval accuracy while significantly improving retrieval efficiency compared with existing methods.
