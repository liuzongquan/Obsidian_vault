---
title: "4DNeX: Feed-Forward 4D Generative Modeling Made Easy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.13154"
tags: ["4DNeX", "单图4D生成", "视频扩散"]
---

# 4DNeX: Feed-Forward 4D Generative Modeling Made Easy

提出首个前馈单图到4D场景生成框架4DNeX，构建4DNeX-10M数据集并微调视频扩散模型，实现高效动态点云与新视角视频合成。

[阅读原文](https://arxiv.org/abs/2508.13154)

## 内容

arXiv:2508.13154v2 Announce Type: replace
Abstract: We present 4DNeX, the first feed-forward framework for generating 4D (i.e., dynamic 3D) scene representations from a single image. In contrast to existing methods that rely on computationally intensive optimization or require multi-frame video inputs, 4DNeX enables efficient, end-to-end image-to-4D generation by fine-tuning a pretrained video diffusion model. Specifically, 1) to alleviate the scarcity of 4D data, we construct 4DNeX-10M, a large-scale dataset with high-quality 4D annotations generated using advanced reconstruction approaches. 2) we introduce a unified 6D video representation that jointly models RGB and XYZ sequences, facilitating structured learning of both appearance and geometry. 3) we propose a set of simple yet effective adaptation strategies to repurpose pretrained video diffusion models for 4D modeling. 4DNeX produces high-quality dynamic point clouds that enable novel-view video synthesis. Extensive experiments demonstrate that 4DNeX outperforms existing 4D generation methods in efficiency and generalizability, offering a scalable solution for image-to-4D modeling and laying the foundation for generative 4D world models that simulate dynamic scene evolution.
