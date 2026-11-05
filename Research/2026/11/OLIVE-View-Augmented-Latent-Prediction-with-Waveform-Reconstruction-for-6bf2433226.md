---
title: "OLIVE: View-Augmented Latent Prediction with Waveform Reconstruction for Speech SSL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.30356"
tags: ["OLIVE", "语音自监督", "波形重建"]
---

# OLIVE: View-Augmented Latent Prediction with Waveform Reconstruction for Speech SSL

提出OLIVE语音自监督框架，联合掩码潜变量预测与波形重建，保留声码器并提升说话人任务。

[阅读原文](https://arxiv.org/abs/2606.30356)

## 内容

arXiv:2606.30356v2 Announce Type: replace
Abstract: We propose Online Latent prediction with Invariant Views and rEconstruction (OLIVE), a self-supervised speech representation learning framework that jointly optimizes analysis and synthesis objectives. OLIVE couples masked latent prediction and waveform reconstruction through a functional separation within a single encoder: reconstruction constrains early encoder features to retain signal-level information, while masked latent prediction shapes later contextual representations for robust downstream performance, with waveform view augmentations defining the invariances they learn. To the best of our knowledge, OLIVE is the first speech SSL model that directly reconstructs waveforms, retains its vocoder after pre-training, and remains competitive on discriminative tasks. Adding reconstruction largely preserves the speech recognition performance of masked latent prediction alone, while improving waveform reconstruction and speaker tasks. Adding waveform mixup and gain augmentations provides a controllable way to shift the representations further toward speaker, generation, and reconstruction tasks, while remaining competitive on recognition and semantic tasks.
