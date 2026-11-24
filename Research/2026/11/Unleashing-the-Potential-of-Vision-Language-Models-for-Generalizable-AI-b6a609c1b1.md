---
title: "Unleashing the Potential of Vision-Language Models for Generalizable AI-Generated Image Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04935"
tags: ["SPC", "AI图像检测", "语义原型校准"]
---

# Unleashing the Potential of Vision-Language Models for Generalizable AI-Generated Image Detection

用文本嵌入初始化冻结图像编码器的线性头，使PE平均准确率从84.8%提升至92.9%。

[阅读原文](https://arxiv.org/abs/2608.04935)

## 内容

arXiv:2608.04935v3 Announce Type: replace
Abstract: A linear classifier trained on frozen DINOv3 features can outperform specialized detectors of AI-generated images in the wild. This success has motivated efforts to further adapt DINOv3 for detection, but we find that the same evaluation protocol underestimates the potential of a vision-language model. When linear probes are trained on images from the same generator, Perception Encoder (PE) performs worse than DINOv3 on in-the-wild benchmarks. Yet real and generated images form more distinct local groups in PE's frozen feature space. Image-text pretraining gives PE a source of supervision directly relevant to this distinction: captions can identify an image as AI-generated, allowing PE to learn high-level semantics about image provenance. Conventional linear probing uses only the image encoder. We introduce Semantic Prototype Calibration (SPC), which instead initializes the linear head of the frozen image encoder with text embeddings that describe real and AI-generated images. Across nine in-the-wild subsets, SPC raises mean accuracy from 84.8\% to 92.9\% for PE and from 81.4\% to 98.5\% for MoEViE. Both models also improve on controlled benchmarks. MoEViE-SPC outperforms specialized detectors with more elaborate task-specific designs. These results establish SPC as a simple and effective baseline for generalizable AI-generated image detection.
