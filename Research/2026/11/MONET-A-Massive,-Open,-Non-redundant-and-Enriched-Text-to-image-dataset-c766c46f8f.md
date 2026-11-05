---
title: "MONET: A Massive, Open, Non-redundant and Enriched Text-to-image dataset"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.21272"
tags: ["MONET", "文生图数据集", "1.038亿"]
---

# MONET: A Massive, Open, Non-redundant and Enriched Text-to-image dataset

发布MONET开放文生图数据集，从29亿原始图文对筛选出1.038亿高质量样本。

[阅读原文](https://arxiv.org/abs/2605.21272)

## 内容

arXiv:2605.21272v2 Announce Type: replace-cross
Abstract: Training large text-to-image models requires high-quality, curated datasets with diverse content and detailed captions. Yet the cost and complexity of collecting, filtering, deduplicating, and re-captioning such corpora at scale hinder open and reproducible research in the field. We introduce MONET, an open Apache 2.0 dataset of 103.8M image-text pairs collected from 2.9B raw pairs across heterogeneous open sources through successive stages of safety filtering, domain-based filtering, exact and near-duplicate removal, and re-captioning with multiple vision-language models covering short to long-form descriptions, and further augmented with synthetically generated samples. Each image is shipped with pre-computed embeddings and annotations to accelerate downstream use. To validate the effectiveness of MONET, we train a 4B-parameter latent diffusion model exclusively on it and reach competitive GenEval and DPG scores, demonstrating that our dataset lowers the barrier to large-scale, reproducible text-to-image research.
