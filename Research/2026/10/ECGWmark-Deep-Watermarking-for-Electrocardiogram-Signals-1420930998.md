---
title: "ECGWmark: Deep Watermarking for Electrocardiogram Signals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13357"
tags: ["ECG水印", "MIT-BIH", "深度水印"]
---

# ECGWmark: Deep Watermarking for Electrocardiogram Signals

提出ECGWmark，为单导联心电信号嵌入患者元数据，结合汉明编码与软判决解码，时间偏移下比特准确率保持90%以上，并保持诊断一致性。

[阅读原文](https://arxiv.org/abs/2610.13357)

## 内容

arXiv:2610.13357v2 Announce Type: replace-cross
Abstract: Wearable electrocardiogram (ECG) recordings pass through multiple networks and systems before automated interpretation, making patient metadata vulnerable to loss. Digital watermarking embeds this metadata directly into the signal. However, conventional ECG watermarking methods fail under temporal desynchronization, and waveform similarity does not guarantee downstream diagnostic preservation. This article presents ECGWmark, a deep watermarking framework for single-lead ECG. A fully convolutional generator embeds the payload without signal quantization, a detector decodes the message frame by frame and verifies watermark presence, and a frozen arrhythmia classifier penalizes changes that would alter diagnostic predictions. To bridge the gap between bit accuracy and whole-message recovery, payloads are protected by extended Hamming codes, validation-selected interleaving, and soft-decision decoding. On the MIT-BIH Arrhythmia Database, ECGWmark maintains over 90\% bit accuracy under time shifts of 10 to 50 samples, where transform baselines fall to chance level. With the coding layer, the protected 16-bit payload achieves 99.86\% exact recovery on clean segments and sustains over 90\% recovery under time shifts, 10\% sample deletion, and 10\% packet loss. Inter-patient evaluation confirms improved ventricular-beat sensitivity with preserved macro-F1. Requiring only 0.56 million parameters and about 15~ms per segment on a desktop CPU, ECGWmark highlights the need to assess physiological watermarking through whole-message recovery and diagnostic consistency.
