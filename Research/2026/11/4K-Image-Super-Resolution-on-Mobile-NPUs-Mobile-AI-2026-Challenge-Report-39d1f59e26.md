---
title: "4K Image Super-Resolution on Mobile NPUs: Mobile AI 2026 Challenge Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00963"
tags: ["4K超分", "移动NPU", "挑战赛"]
---

# 4K Image Super-Resolution on Mobile NPUs: Mobile AI 2026 Challenge Report

Mobile AI 2026挑战赛设计移动NPU上Full HD到4K超分方案，顶级方案5ms内达30dB PSNR。

[阅读原文](https://arxiv.org/abs/2611.00963)

## 内容

arXiv:2611.00963v1 Announce Type: cross
Abstract: Image super-resolution is widely used on mobile devices for upscaling various types of image data. This creates a need for efficient deep learning-based models that are not only performant but can also be deployed on neural processing units (NPUs) present in the majority of mobile and IoT chipsets. In this Mobile AI challenge, we address this problem and propose the participants to design fast solutions that can upsample images from Full HD to 4K resolution while running on popular mobile NPUs from Qualcomm and MediaTek. For this, the participants were provided with the DIV2K dataset and trained models to do an efficient 3X image upscaling. The competition had two tracks: in the first track, the models had to be fully quantized (INT8), and the runtime of all models was evaluated on the Qualcomm Snapdragon 8 Elite Gen 5 NPU. In the second track, the participants were developing floating-point solutions that were evaluated on the MediaTek Dimensity 9500 NPU. Top solutions proposed in this challenge are able to reconstruct 4K images under 5 milliseconds while reaching a PSNR score of 30 dB. A comprehensive description of the models developed in the challenge is provided in this paper.
