---
title: "ASR Personalization in Pathological Voice: Accuracy, Efficiency, and Duration Effects"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24572"
tags: ["Whisper LoRA", "病理语音", "个性化ASR"]
---

# ASR Personalization in Pathological Voice: Accuracy, Efficiency, and Duration Effects

分析Whisper在病理语音单说话人适配中的LoRA放置策略，发现全注意力LoRA在精度与时间上折中最优。

[阅读原文](https://arxiv.org/abs/2610.24572)

## 内容

arXiv:2610.24572v1 Announce Type: cross
Abstract: Automatic Speech recognition (ASR) struggles with Pathological speech due to persistent speaker-specific mismatch. In clinical and accessibility scenarios, only limited target-speaker data is typically available, making full model retraining impractical. We present a component-level analysis of LoRA adaptation in Whisper, investigating how adapter placement interacts with the model size, training efficiency and utterance-duration in single-speaker settings. Our experimental comparative study shows that while scaling reduces errors, it does not eliminate mismatch. Furthermore, the full attention LoRa provides the most reliable accuracy, and the best time--accuracy trade-off. Improvements vary across utterance length, with medium-length recordings benefiting the most, while short and long utterances remain challenging. These findings highlight the importance of adaptation placement and duration-dependent evaluation, under challenging, data-scarce personalization scenarios.
