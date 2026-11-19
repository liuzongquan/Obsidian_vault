---
title: "Visual Token Coding for Video Multimodal Large Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.28008"
tags: ["VTC", "视觉token压缩", "视频MLLM"]
---

# Visual Token Coding for Video Multimodal Large Language Models

借鉴视频编码的帧预测与残差压缩视觉token，50%压缩下保持98.4%性能。

[阅读原文](https://arxiv.org/abs/2608.28008)

## 内容

arXiv:2608.28008v2 Announce Type: replace
Abstract: In this paper, we propose a new token compression paradigm for video Multimodal Large Language Models (MLLMs), termed Visual Token Coding ($VTC$). Inspired by classical video coding principles, e.g., HEVC, VTC performs structured compression by predicting the I/P frames of a video and measuring their frame-wise residuals to estimate token redundancy. Based on this base paradigm, we further extend VTC with a set of dynamic budgeting designs towards more cost-effective token coding, termed $VTC\_{dy}$. To validate VTC and $VTC\_{dy}$, we apply them to three MLLMs and conduct experiments on a set of video understanding benchmarks. The experimental results show that as a base paradigm, VTC can achieve an average performance retention of 98.4% on Qwen3-VL under a 50% token compression ratio, and the enhanced $VTC\_{dy}$ can further improve the retention to 100.3%, outperforming a set of compared methods. Moreover, as a plug-and-play design, VTC requires no additional tuning of MLLMs for token coding. Our code is given in the supplementary materials.
