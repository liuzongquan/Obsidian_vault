---
title: "Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04915"
tags: ["Wayfarer", "3DGS世界", "VLM校验"]
---

# Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation

Wayfarer免训练地从单图或文本扩展3DGS世界，用累积3D世界条件化生成并由VLM代理校验一致性。

[阅读原文](https://arxiv.org/abs/2612.04915)

## 内容

arXiv:2612.04915v1 Announce Type: new
Abstract: We present Wayfarer, a training-free method that builds and expands 3D Gaussian Splatting (3DGS) worlds from an image or text prompt, supporting all-direction viewing and exploration far from the starting position. Maintaining consistency over such expansion is challenging: video-based methods build 3D worlds from many frames, whose residual inconsistencies accumulate over long routes and blur the reconstruction, while a few wide-coverage panoramas from an image generator reconstruct sharply but can conflict when fused into a shared 3D world. Our key idea is to use the accumulated 3D world as both a condition for image generation and a reference for consistency verification. Given this condition, the image generator creates only unseen regions and missing detail, which avoids new inconsistency in observed content. A vision-language model (VLM) agent system further checks consistency in the generated panoramas and the updated 3D world. Its feedback guides repair and subsequent expansion, helping preserve previously observed content as the world grows. Experiments show that Wayfarer produces sharper and more complete worlds than existing methods over long routes. Wayfarer also supports user interaction, such as editing the world and guiding the direction of exploration.
