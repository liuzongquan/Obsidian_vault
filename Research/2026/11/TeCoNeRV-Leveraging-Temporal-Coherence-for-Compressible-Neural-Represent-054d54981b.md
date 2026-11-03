---
title: "TeCoNeRV: Leveraging Temporal Coherence for Compressible Neural Representations for Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.16711"
tags: ["TeCoNeRV", "视频压缩", "神经表示"]
---

# TeCoNeRV: Leveraging Temporal Coherence for Compressible Neural Representations for Videos

提出TeCoNeRV，利用时间一致性正则和残差存储提升基于超网络的视频神经表示压缩效率。

[阅读原文](https://arxiv.org/abs/2602.16711)

## 内容

arXiv:2602.16711v2 Announce Type: replace
Abstract: Implicit Neural Representations (INRs) have recently demonstrated impressive performance for video compression. However, since a separate INR must be overfit for each video, scaling to high-resolution videos while maintaining encoding efficiency remains a significant challenge. Hypernetwork-based approaches predict INR weights (hyponetworks) for unseen videos at high speeds, but with low quality, large compressed size, and prohibitive memory needs at higher resolutions. We address these fundamental limitations through three key contributions: (1) an approach that decomposes the weight prediction task spatially and temporally, by breaking short video segments into patch tubelets, to reduce pretraining memory overhead across resolutions; (2) a residual-based storage scheme that captures only differences between consecutive segment representations, significantly reducing bitstream size; and (3) a temporal coherence regularization framework that encourages changes in the weight space to be correlated with changes in video, making residuals even smaller. Our proposed method, TeCoNeRV, achieves substantial improvements of 2.47dB and 4.94dB PSNR over the baseline at 480p and 720p on UVG, with 36% lower bitrates and 1.5-3${\times}$ faster encoding speeds. With our low memory usage, we are the first hypernetwork approach to demonstrate results at $480$p, $720$p and $1080$p on UVG, HEVC and MCL-JCV. Our project page is available at https://namithap10.github.io/teconerv/.
