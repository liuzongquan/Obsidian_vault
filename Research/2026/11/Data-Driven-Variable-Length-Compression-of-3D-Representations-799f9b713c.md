---
title: "Data-Driven Variable-Length Compression of 3D Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21802"
tags: ["3D压缩", "变长编码", "率失真"]
---

# Data-Driven Variable-Length Compression of 3D Representations

提出学习式变长3D表示压缩方法，按形状复杂度自适应码率并改善网格与SDF的率失真。

[阅读原文](https://arxiv.org/abs/2611.21802)

## 内容

arXiv:2611.21802v1 Announce Type: new
Abstract: Compressing 3D shapes is important for the efficiency of many applications, yet existing methods either cannot leverage dataset-level statistics or use a fixed compression ratio for all shapes. We propose a learned variable-length compression method that exploits structure across a training dataset while adapting compressed representation size to individual shape complexity using only fast feed-forward inference. Our method operates on general latent representations and improves rate-distortion for both meshes and signed distance fields. Code is available at https://github.com/voilalab/varlen-3D.
