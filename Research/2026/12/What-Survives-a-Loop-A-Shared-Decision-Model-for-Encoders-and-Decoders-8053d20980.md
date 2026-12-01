---
title: "What Survives a Loop? A Shared Decision Model for Encoders and Decoders"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40948"
tags: ["循环Transformer", "深度读取", "CommonsenseQA"]
---

# What Survives a Loop? A Shared Decision Model for Encoders and Decoders

提出Looped Attention Residuals，让子层按权重读取历史输出，四轮循环下编码器准确率提升10.23个点。

[阅读原文](https://arxiv.org/abs/2611.40948)

## 内容

arXiv:2611.40948v1 Announce Type: new
Abstract: A looped Transformer refines token representations by applying the same layers across successive passes. With additive residuals, each pass receives a single accumulated state per token. Attending to every earlier sublayer output would let the model reweight individual updates, but each pass would lengthen the list it must read. We investigate whether bidirectional encoders and causal decoders benefit equally from access to this history when selecting a commonsense answer. Our Looped Attention Residuals model lets each sublayer weight earlier outputs from the current pass individually and read a separate tokenwise sum from each completed pass. We pretrain eight variants on the same 3B FineWeb-Edu tokens, varying the backbone, the number of passes (one or four), and the residual connection. All models score the five CommonsenseQA candidates with the same decision rule. Before supervised fine-tuning, we compare learning from concept descriptions, ranking candidate answers to relation questions, and applying the two stages in sequence. With four passes and direct fine-tuning, replacing additive residuals with depth reads raises held-out accuracy by $10.23$ percentage points for the encoder and $0.96$ for the decoder. Relation ranking alone improves on direct fine-tuning for all eight variants and six released baselines. Modeling descriptions before ranking brings the Looped Attention Residuals encoder to $50.36\%$. Both looped decoders outperform GPT-Neo-125M on all four training routes with roughly one hundredth of its reported pretraining token exposure.
