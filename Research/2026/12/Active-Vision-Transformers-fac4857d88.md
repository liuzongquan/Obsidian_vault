---
title: "Active Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39952"
tags: ["aViTs", "中央凹分词", "10倍省算力"]
---

# Active Vision Transformers

aViTs用中央凹分词与空间记忆压缩视觉基础模型计算，最高省10倍算力，iPhone 13达37fps。

[阅读原文](https://arxiv.org/abs/2611.39952)

## 内容

arXiv:2611.39952v1 Announce Type: new
Abstract: To meet the tight latency and power constraints of edge devices, we propose Active Vision Transformers (aViTs), an architecture that can adapt pre-trained task-agnostic vision foundation models, such as DINO, to be more compute efficient via foveated tokenisation. We add a persistent lightweight spatial memory to accumulate dense scene features over time and show aViTs can accurately capture the features from a range of different teacher models. To our knowledge, we outperform all other active vision foundation models on 2D image tasks such as segmentation and depth prediction, with comparable/fewer FLOPs and only 22 hours of training on a single GPU. We show that an aViT can achieve results that are competitive with a full ViT-B/L encoder while being up to 10$\times$ computationally cheaper. We demonstrate our method with VGGT-Omega's encoder running in real-time 37 fps (iPhone 13). Project Page: https://www.shinjeongkim.com/avit/
