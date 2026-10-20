---
title: "OmniGround: Strengthening Omni-Modal Temporal Grounding via Attention-Consistency Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25929"
tags: ["OmniGround", "全模态时序定位", "注意力一致性"]
---

# OmniGround: Strengthening Omni-Modal Temporal Grounding via Attention-Consistency Training

论文提出TACG后训练方法弥合时序生成差距，训练OmniGround在LongVALE达37.5 mIoU、UnAV-100达35.7 mIoU。

[阅读原文](https://arxiv.org/abs/2610.25929)

## 内容

arXiv:2610.25929v1 Announce Type: new
Abstract: Omni-modal large language models can jointly understand video, audio, and text, yet they remain weak at temporal grounding, a capability essential for real-world audio-visual applications. To understand this limitation, we look beyond final predictions and examine the model's internal temporal evidence. We identify a temporal generation gap: the internal attention of the model localizes the target moment more accurately than the timestamps it generates. To close this gap, we propose TACG (Temporal Attention-Consistency Grounding), a post-training method that treats internal attention as a reliable temporal pivot and aligns it with both the model prediction and the ground-truth annotation through attention-consistency training. We further build a 580K-sample training dataset by reconstructing temporal QA from dense audio-visual annotations and organizing general omni-modal instruction data. Using TACG and this training dataset, we train OmniGround, a general-purpose omni-modal model with stronger temporal grounding capability, without injecting any additional temporal cues. OmniGround reaches state-of-the-art omni-modal temporal grounding, including 37.5 mIoU on LongVALE and 35.7 mIoU on UnAV-100, while staying competitive on both general audio-visual understanding and vision-only grounding.
