---
title: "AlbumVSR: Identity-Preserving Face Video Super-Resolution from a Personal Photo Album"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39001"
tags: ["AlbumVSR", "人脸超分", "身份保持"]
---

# AlbumVSR: Identity-Preserving Face Video Super-Resolution from a Personal Photo Album

提出以个人相册为身份参考的一步流式扩散人脸视频超分方法，ArcFace相似度由0.586升至0.670。

[阅读原文](https://arxiv.org/abs/2610.39001)

## 内容

arXiv:2610.39001v1 Announce Type: new
Abstract: Severe blur, downsampling, noise, and compression can erase the identity cues needed to faithfully restore a person's face. We therefore use photographs of the same person as an external source of identity. AlbumVSR conditions a frozen, one-step streaming diffusion transformer on a personal album. We use four MagFace/CLIP set tokens to encode the album, and 64 texture tokens which come from a fused UV atlas rendered at the current window's estimated face pose. These tokens are appended to the transformer's cached cross-attention context. On an identity-disjoint VoxCeleb2 benchmark with heavy synthetic degradation, AlbumVSR raises ArcFace similarity to the ground truth from 0.586 to 0.670 and face PSNR from 24.98 to 26.71 dB. On the 91 test identities, its mean identity similarity is higher than that of all 14 baselines.
