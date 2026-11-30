---
title: "EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35159"
tags: ["EmbedAnythingAV", "激光雷达", "多模态检索"]
---

# EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving

为Qwen3-VL-Embedding增加激光雷达、雷达与自车轨迹流，实现自动驾驶多模态语义检索。

[阅读原文](https://arxiv.org/abs/2611.35159)

## 内容

arXiv:2611.35159v1 Announce Type: new
Abstract: Mining large-scale driving logs plays a key role in the development and evaluation of models for autonomous driving. Multimodal embedding models are an attractive solution for this task, directly embedding raw video clips into a shared semantic latent space, allowing for straightforward semantic search. However, existing models primarily support conventional modalities, leaving critical autonomous driving sensor modalities, such as LiDAR and radar, unsupported. To address this gap, we introduce EmbedAnythingAV, the first demonstration of how to extend a general-purpose embedding model to novel LiDAR, radar and ego trajectory modalities for autonomous driving. Building on Qwen3-VL-Embedding, we extend its architecture with dedicated LiDAR and radar processing streams, leveraging modality-specific encoders and tokenization schemes to generate ingestible point cloud representations for the model backbone. Ego trajectories are incorporated through an engineered template structure that transforms the trajectories into a text sequence that is compatible with the existing text encoder. To accommodate differing levels of language supervision within driving data, we investigate two training strategies for EmbedAnythingAV: supervised contrastive learning, in which new modalities are directly supervised with text descriptions, and video-mediated contrastive learning, in which video is exploited as a bridge modality through LiDAR-video and radar-video contrastive learning. To evaluate our model's capabilities, we construct two retrieval benchmarks from the nuReasoning and CASCADE datasets, supporting text-to-video, text-to-LiDAR, text-to-trajectory, and text-to-radar retrieval. On these benchmarks, we demonstrate (1) successful semantic retrieval of the novel sensor modalities and (2) improvement over the video-only baseline using a linear late fusion scheme to combine multiple modality embeddings.
