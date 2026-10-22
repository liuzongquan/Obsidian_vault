---
title: "Loomis Painter: Learning Painting Processes by Reversing Image-to-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.17344"
tags: ["Loomis Painter", "绘画过程生成", "反转视频生成"]
---

# Loomis Painter: Learning Painting Processes by Reversing Image-to-Video Generation

用反向图像到视频序列训练以保持参考注意力，重建连贯绘画过程并支持跨媒介迁移，LPIPS和DINO指标领先。

[阅读原文](https://arxiv.org/abs/2511.17344)

## 内容

arXiv:2511.17344v4 Announce Type: replace
Abstract: Step-by-step painting tutorials are used for learning artistic techniques, but existing video resources lack interactivity and personalization. While recent generative models have advanced artistic image synthesis, they still struggle to generate temporally and structurally consistent videos. Video models excel in consistent frame generation, yet fine-tuning an image-to-video model on forward painting sequences creates a long-range dependency on the first-frame reference, disrupting its pretrained attention pattern and hindering reconstruction. We address this issue by training on reversed sequences that better preserve the reference-attention behavior. Building on this, we present Loomis Painter, a framework for reconstructing coherent painting processes. We further introduce a media-transfer training strategy that decouples input appearance from the target process, enabling generation across different artistic media. Trained on a curated dataset of real-world painting processes, our method outperforms existing baselines across LPIPS, DINO, and CLIP metrics and is consistently preferred in expert and non-expert user studies. Code available at https://github.com/Markus-Pobitzer/wlp.
