---
title: "Transformer-based segmentation of prosodic boundaries in Brazilian Portuguese"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.07408"
tags: ["SAMPA", "韵律边界", "Whisper"]
---

# Transformer-based segmentation of prosodic boundaries in Brazilian Portuguese

基于Whisper large-v3微调的巴西葡语韵律边界分割器SAMPA，留出测试集F1达0.731。

[阅读原文](https://arxiv.org/abs/2607.07408)

## 内容

arXiv:2607.07408v2 Announce Type: cross
Abstract: Automatic prosodic segmentation identifies boundaries between speech units from acoustic and linguistic evidence. Although recent deep learning approaches have produced strong results for English, automatic segmentation for Brazilian Portuguese (BP) still relies mostly on rule-based or traditional machine-learning methods. This paper presents SAMPA, a Whisper-based segmenter that transcribes BP speech while inserting explicit markers for terminal prosodic boundaries. We fine-tune Whisper large-v3 on manually segmented recordings from the NURC-SP dataset and evaluate different training and test-time filtering configurations, including out-of-distribution testing on the MuPe-Diversidades dataset. SAMPA achieves competitive boundary-detection performance across settings, with the best models reaching F1=0.731 on the held-out test split and F1=0.796 on MuPe-Diversidades. Finally, through n-gram and acoustic-visual analyses, we show that our model follows morphosyntactic, semantic, and prosodic cues for detecting prosodic boundaries.
