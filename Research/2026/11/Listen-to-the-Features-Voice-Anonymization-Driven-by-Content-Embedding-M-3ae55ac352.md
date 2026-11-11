---
title: "Listen to the Features: Voice Anonymization Driven by Content Embedding Matching over Signal Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.09767"
tags: ["语音匿名化", "wav2vec2", "内容嵌入"]
---

# Listen to the Features: Voice Anonymization Driven by Content Embedding Matching over Signal Reconstruction

基于冻结wav2vec2内容嵌入与矢量量化实现语音匿名化，WER 2.53、EER 13.39，并保留部分情感。

[阅读原文](https://arxiv.org/abs/2607.09767)

## 内容

arXiv:2607.09767v2 Announce Type: replace-cross
Abstract: The paper presents a voice anonymization model focusing on preserving content rather than producing realistic speech. It relies on content embeddings extracted from a frozen pretrained wav2vec2 encoder. These embeddings are decoded into an anonymized signal using vector quantization and a HiFi-GAN vocoder, both trained on LibriTTS without any waveform reconstruction loss or speaker embedding mapping. The training objective enforces that embeddings of the anonymized signal match those of the original one. While training, an auxiliary speaker classification branch with a gradient reversal layer is used to discard speakerspecific information. Results show that this straightforward embedding-based approach achieves very low WER (2.53) with an anonymization performance (EER 13.39) ranking within first level for VPC. Notably, emotions are partially preserved (UAR 43.91), even without a supporting training objective, while the anonymized voice is audible without reconstruction loss.
