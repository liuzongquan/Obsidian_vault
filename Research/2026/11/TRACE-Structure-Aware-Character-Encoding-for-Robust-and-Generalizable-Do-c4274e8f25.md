---
title: "TRACE: Structure-Aware Character Encoding for Robust and Generalizable Document Watermarking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.12873"
tags: ["TRACE", "文档水印", "扩散模型"]
---

# TRACE: Structure-Aware Character Encoding for Robust and Generalizable Document Watermarking

提出TRACE结构感知文档水印，用扩散模型对字符结构做局部编码，跨介质传输PSNR提升超5 dB。

[阅读原文](https://arxiv.org/abs/2603.12873)

## 内容

arXiv:2603.12873v2 Announce Type: replace
Abstract: We propose TRACE, a structure-aware framework leveraging diffusion models for localized character encoding to embed data. Unlike existing methods that rely on edge features or pre-defined codebooks, TRACE exploits character structures that provide inherent resistance to noise interference due to their stability and unified representation across diverse characters. Our framework comprises three key components: (1) adaptive diffusion initialization that automatically identifies handle points, target points, and editing regions through specialized algorithms including movement probability estimator (MPE), target point estimation (TPE) and mask drawing model (MDM), (2) guided diffusion encoding for precise movement of selected point, and (3) masked region replacement with a specialized loss function to minimize feature alterations after the diffusion process. Comprehensive experiments demonstrate \name{}'s superior performance over state-of-the-art methods, achieving more than 5 dB improvement in PSNR and 5\% higher extraction accuracy following cross-media transmission. \name{} achieves broad generalizability across multiple languages and fonts, making it particularly suitable for practical document security applications.
