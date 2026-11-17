---
title: "AFRNet: Adaptive Frequency Redistribution Network for Image Deraining"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20522"
tags: ["AFRNet", "图像去雨", "小波子带"]
---

# AFRNet: Adaptive Frequency Redistribution Network for Image Deraining

提出跨子带调制的自适应频率重分配网络，缓解分带去雨的残雨与细节过平滑问题。

[阅读原文](https://arxiv.org/abs/2611.20522)

## 内容

arXiv:2611.20522v1 Announce Type: new
Abstract: Image deraining aims to recover rain-free images from rain-degraded observations. Recent frequency-aware deraining methods have demonstrated promising performance by removing rain artifacts in the spectral domain. However, since rain artifacts and background textures often appear in several correlated subbands, prior frequency-domain deraining models still enhance frequency subbands separately. Such band-wise processing limits information exchange across subbands. Without context from other subbands, rain and clean content that appear together in one subband cannot be separated. This leads to either residual rain streaks or over-smoothing of fine details. To address this limitation, we propose AFRNet, an Adaptive Frequency Redistribution Network for image deraining. First, we introduce an Adaptive Frequency Recombination Module (AFRM) that performs cross-band modulation among wavelet subbands, enabling information interaction and adaptive recombination of degraded frequency components. We then develop a Subband Compensation Block (SCB) that compensates for decoder subband degradation by leveraging encoder subband features through inter-subband attention in the wavelet domain, alleviating detail loss during reconstruction. Extensive experiments demonstrate that AFRNet achieves competitive performance and consistent results across diverse deraining benchmarks.
