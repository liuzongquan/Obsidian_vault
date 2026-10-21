---
title: "TrajTok: Learning Trajectory Tokens enables better Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.22779"
tags: ["TrajTok", "视频Tokenizer", "TrajViT2"]
---

# TrajTok: Learning Trajectory Tokens enables better Video Understanding

提出端到端视频分词器TrajTok，单次前向生成物体轨迹令牌，并训练出视频CLIP模型TrajViT2，在分类与检索基准上领先。

[阅读原文](https://arxiv.org/abs/2602.22779)

## 内容

arXiv:2602.22779v4 Announce Type: replace
Abstract: Tokenization in video models, typically through patchification, generates an excessive and redundant number of tokens. This severely limits video efficiency and scalability. While recent trajectory-based tokenizers offer a promising solution by decoupling video duration from token count, they rely on complex external segmentation and tracking pipelines that are slow and task-agnostic. We propose TrajTok, an end-to-end video tokenizer module that is fully integrated and co-trained with video models for a downstream objective, dynamically adapting its token granularity to semantic complexity, independent of video duration. TrajTok contains a unified segmenter that performs implicit clustering over pixels in both space and time to directly produce object trajectories in a single forward pass. By prioritizing downstream adaptability over pixel-perfect segmentation fidelity, TrajTok is lightweight and efficient, yet empirically improves video understanding performance. With TrajTok, we implement a video CLIP model trained from scratch (TrajViT2). It achieves the best accuracy at scale across both classification and retrieval benchmarks, while maintaining efficiency comparable to the best token-merging methods. TrajTok also proves to be a versatile component beyond its role as a tokenizer. We show that it can be seamlessly integrated as either a probing head for pretrained visual features (TrajAdapter) or an alignment connector in vision-language models (TrajVLM) with especially strong performance in long-video reasoning.
