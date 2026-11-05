---
title: "Confucius4-R2T2: A Stable-Prefix Streaming ASR Model for Real Real-Time Transcription"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06043"
tags: ["流式ASR", "稳定前缀", "Qwen3-ASR"]
---

# Confucius4-R2T2: A Stable-Prefix Streaming ASR Model for Real Real-Time Transcription

网易有道发布Confucius4-R2T2流式ASR，基于最长稳定前缀微调，输出不回改并开源权重。

[阅读原文](https://arxiv.org/abs/2611.06043)

## 内容

arXiv:2611.06043v1 Announce Type: cross
Abstract: Streaming speech recognition is increasingly consumed by machines, such as translators and voice agents, that act on each token as it appears. A token that is later revised costs wasted work or a wrong action. In this work, we present Confucius4-R2T2 (short for Real Real-Time Transcription), a stable-prefix streaming ASR model that never modifies its earlier output while maintaining high accuracy and low latency. R2T2 is obtained by post-training Qwen3-ASR-1.7B on 1,500 hours of Chinese and English audio while freezing its pre-trained audio encoder and projector. The adaptation is based on the concept of Longest Stable Prefix (LSP), a new notion that we introduce in this work. We prove that LSP is monotone under the prefix order, consistent with the full-audio output, and maximal among labels that equal a whole earlier output. Learning from LSP labels converts a full-context model into a stable-prefix streaming one without any architectural change. Extensive evaluations show that R2T2 brings streaming recognition close to the base model's full-context quality while delivering stable text with low emission lag. Its gains extend beyond the post-training languages, demonstrating a practical path from full-context ASR to stable streaming. We open-source the model weights and code at https://huggingface.co/netease-youdao/Confucius4-R2T2 and https://github.com/netease-youdao/Confucius4-R2T2.
