---
title: "Every Query Routes Itself: Accelerating Video Diffusion Transformers with Per-Query Routed Sparse Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24479"
tags: ["PQRS", "稀疏注意力", "视频扩散"]
---

# Every Query Routes Itself: Accelerating Video Diffusion Transformers with Per-Query Routed Sparse Attention

提出免训练逐查询路由稀疏注意力PQRS，仅聚类键并让每个查询自选键簇，在Wan和HunyuanVideo上实现1.66-2.10倍加速。

[阅读原文](https://arxiv.org/abs/2611.24479)

## 内容

arXiv:2611.24479v1 Announce Type: new
Abstract: Self-attention over long token sequences dominates the inference cost of video diffusion transformers. Clustering-based sparse attention clusters both queries and keys and lets all queries in a cluster share one selection of key clusters. We show that this sharing limits accuracy: with key clusters and density fixed, attention grows more accurate as the query clusters are refined, and is most accurate when each query selects on its own, which needs no query clustering at all. We therefore propose Per-Query Routed Sparse Attention (PQRS), a training-free method that clusters only keys, lets each query select its own key clusters, and compensates for the unselected ones with their centroids. Per-query selections leave no query tile with a shared key list, so PQRS traverses key clusters instead of queries, buckets queries with identical selections into dense tasks, and merges their partial results in one pass under a fixed softmax offset carried from the previous denoising step. On four text-to-video and image-to-video models from the Wan and HunyuanVideo families, PQRS is the fastest of all the sparse attention methods we evaluate and the closest to the dense output, reaching $28.9$ dB PSNR on Wan2.1-T2V and $35.4$ dB on HunyuanVideo at $1.66$--$2.10\times$ end-to-end speedup.
