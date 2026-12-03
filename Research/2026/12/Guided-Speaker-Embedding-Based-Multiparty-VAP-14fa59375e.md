---
title: "Guided Speaker Embedding Based Multiparty VAP"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03513"
tags: ["gMuVAP", "说话人嵌入", "轮次预测"]
---

# Guided Speaker Embedding Based Multiparty VAP

论文提出gMuVAP，用混合语音中的说话人画像补充人脸嵌入并引入标识符随机丢弃，人脸不可见时准确率优于MuVAP。

[阅读原文](https://arxiv.org/abs/2612.03513)

## 内容

arXiv:2612.03513v1 Announce Type: cross
Abstract: Turn-taking prediction in multi-party conversations is important for spoken dialogue systems operating in the wild. A previous method, Multimodal Multiparty Voice Activity Projection (MuVAP), can predict turn-taking events for conversations with any number of speakers using single-channel mixture speech and face embeddings. However, because it relies only on face embeddings to identify speakers, its performance drops sharply when faces become invisible due to occlusion or movement outside the camera frame. We propose Guided Speaker Embedding-based MuVAP (gMuVAP), which uses each speaker's profile extracted from the mixture as an additional identifier alongside face embeddings. The proposed method iteratively updates these speaker profiles using its own predicted voice activity for each speaker as a guide. Furthermore, we introduce identifier dropout, which randomly drops face embeddings and speaker profiles during training to improve robustness when one of the identifiers is missing. Experiments show that gMuVAP maintains performance comparable to MuVAP when faces are visible, while achieving higher accuracy when visual information is missing. Our source code is available at https://github.com/OU-sigma-dis/gmuvap.
