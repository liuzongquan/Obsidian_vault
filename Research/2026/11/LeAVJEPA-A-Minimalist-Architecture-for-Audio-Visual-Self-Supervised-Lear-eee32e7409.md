---
title: "LeAVJEPA: A Minimalist Architecture for Audio-Visual Self-Supervised Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06226"
tags: ["LeAVJEPA", "音视频自监督", "模态dropout"]
---

# LeAVJEPA: A Minimalist Architecture for Audio-Visual Self-Supervised Learning

首个基于LeJEPA免塌缩目标的音视频自监督编码器，冻结评测AudioSet-20K达36.0 mAP。

[阅读原文](https://arxiv.org/abs/2610.06226)

## 内容

arXiv:2610.06226v2 Announce Type: replace-cross
Abstract: Prior audio-visual self-supervised learning methods rely on mechanisms such as EMA target encoders, prediction heads, reconstruction decoders, and contrastive losses. We introduce LeAVJEPA, the first audio-visual encoder trained under LeJEPA's collapse-free objective. A single early-fusion Vision Transformer processes audio, video, and joint audio-video inputs. Modality dropout treats a missing modality as another view of the same event, making cross-modal alignment implicit in the objective. The model aligns global embeddings with modality-specific local embeddings, and SIGReg prevents representational collapse. A controlled ablation identifies modality dropout as the key mechanism for audio-visual alignment. Despite the architectural simplicity, LeAVJEPA reaches 36.0 mAP on AudioSet-20K and 91.3% accuracy on ESC-50 under frozen evaluation. After fine-tuning, it reaches 61.1% accuracy on VGGSound, and its embeddings support zero-shot audio-visual retrieval.
