---
title: "Aligning Forest and Trees in Images & Long Captions for Visually Grounded Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.02977"
tags: ["CAFT", "长文本检索", "视觉语言"]
---

# Aligning Forest and Trees in Images & Long Captions for Visually Grounded Understanding

提出CAFT联合局部文本-区域与全局图文对齐，在六个长文本检索基准取得SOTA。

[阅读原文](https://arxiv.org/abs/2602.02977)

## 内容

arXiv:2602.02977v3 Announce Type: replace-cross
Abstract: Vision-language models such as CLIP often struggle to faithfully understand long, detail-rich captions, relying on dominant scene cues while overlooking fine-grained visual evidence. We propose a hierarchical vision-language learning principle for understanding scenes as part-to-whole compositions: before forming a whole-scene representation, a model should uncover what semantic parts appear where in the image. To this end, we propose CAFT (Cross-domain Alignment of Forest and Trees), a vision-language model that jointly learns local text-region alignment at intermediate representations and global image-text alignment at the final representation. Exploiting the organization of long captions, where local descriptions often correspond to scene parts, CAFT employs a fine-to-coarse image encoder and a part-whole text encoder to discover localized part semantics and progressively compose them into a global image-text representation. Trained on 30M image-text pairs, CAFT achieves state-of-the-art performance on six long-text retrieval benchmarks and exhibits strong scaling behavior. Experiments show that CAFT learns fine-grained representations that localize textual semantics in image regions without explicit region-level supervision.
