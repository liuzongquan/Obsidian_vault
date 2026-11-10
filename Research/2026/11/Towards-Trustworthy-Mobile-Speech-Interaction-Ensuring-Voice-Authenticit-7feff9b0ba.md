---
title: "Towards Trustworthy Mobile Speech Interaction: Ensuring Voice Authenticity and Transmission Integrity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11777"
tags: ["MoBiMark", "超声声纹", "语音水印"]
---

# Towards Trustworthy Mobile Speech Interaction: Ensuring Voice Authenticity and Transmission Integrity

MoBiMark用手机扬声器与麦克风采集声道超声特征生成动态双层水印，50名用户四款机型上源与传播攻击平均准确率99.79%。

[阅读原文](https://arxiv.org/abs/2611.11777)

## 内容

arXiv:2611.11777v1 Announce Type: cross
Abstract: The rapid progress of generative speech models has made high-fidelity voice cloning and editing cheap, fast, and widely accessible, weakening the security of voiceprint-based authentication in mobile speech interactions. Existing speech watermarking techniques focus on offline protection or watermarking synthetic speech, and thus cannot verify whether a live utterance originates from the genuine speaker at capture time. We present \textit{MoBiMark}, a real-time \textbf{mo}bile \textbf{bi}ologic speech water\textbf{mark}ing system that binds ultrasonic articulatory signatures to speech content and embeds a dynamic watermark during capture. MoBiMark emits a multi-frequency ultrasonic probe on commodity smartphones, extracts echo features from the vocal tract, and fuses them with a content-dependent speech embedding to produce a dual-layer dynamic watermark combining a persistent user identifier (UID) and a per-utterance speech identifier (SID), enabling both source authentication and propagation-time tamper detection. A jointly trained embedder and detector injects the watermark while preserving perceptual quality, and system-level optimization with INT8 quantization enables lightweight on-device deployment. Evaluated on 50 users across four smartphone models, MoBiMark achieves an average 99.79% accuracy in source and propagation attacks, with negligible impact on speech quality and intelligibility.
