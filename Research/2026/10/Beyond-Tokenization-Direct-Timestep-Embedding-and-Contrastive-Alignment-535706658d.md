---
title: "Beyond Tokenization: Direct Timestep Embedding and Contrastive Alignment for Time-Series Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.18986"
tags: ["CADE", "时序问答", "直接时间步嵌入"]
---

# Beyond Tokenization: Direct Timestep Embedding and Contrastive Alignment for Time-Series Question Answering

提出CADE框架，用逐点线性编码与MLP将时间步直接映射进LLM嵌入空间，并以单向对比对齐，在Time-MQA六个任务上超过开源与闭源基线。

[阅读原文](https://arxiv.org/abs/2606.18986)

## 内容

arXiv:2606.18986v2 Announce Type: replace
Abstract: Recent advances in large language models (LLMs) have given rise to time-series question answering (TSQA), which formulates time-series analysis as natural-language question answering. However, directly feeding raw numerical series into LLMs suffers from a tokenization bottleneck: Byte Pair Encoding fragments continuous values into unstable tokens whose embeddings lack meaningful metric structure, resulting in the loss of magnitude, scale, and trend information. Prior methods use patch-based encoders that split the series into fixed windows, locking in one granularity that breaks patterns and hides exact timesteps, through a separate module that rarely transfers across datasets with different lengths or sampling rates. To address this challenge, we propose CADE (Contrastive Alignment with Direct Embedding), a novel framework for TSQA built upon two key components: direct timestep embedding and semantic alignment. The proposed framework maps each timestep directly into the LLM embedding space through a point-wise linear encoder and MLP projector, preserving exact index-level access while eliminating the need for patching and padding. To further bridge the semantic gap between time-series and language representations, we introduce a novel one-directional supervised contrastive loss that aligns time-series embeddings with frozen class-name text anchors. Experimental results on the public Time-MQA benchmark demonstrate that our framework consistently improves performance across six TSQA tasks, outperforming both open-source and proprietary LLM baselines.
