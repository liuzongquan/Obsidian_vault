---
title: "MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04811"
tags: ["MLLM-Edit", "图像伪造检测", "像素级定位"]
---

# MLLM-Edit: Benchmarking Image Forgery Detection and Localization under MLLM-based Editing

发布MLLM-Edit基准，含24万+MLLM编辑篡改图像及像素级标注，现有伪造检测定位方法显著退化。

[阅读原文](https://arxiv.org/abs/2612.04811)

## 内容

arXiv:2612.04811v1 Announce Type: new
Abstract: Multimodal large language models (MLLMs) enable prompt-driven image editing, introducing a new challenge for image forgery detection and localization (IFDL). Unlike traditional or mask-guided editing, MLLM-based editing may re-synthesize both tampered and non-tampered regions, weakening the correspondence between tampering regions and pixel-level forensic discrepancies. To study this emerging paradigm, we introduce MLLM-Edit, a large-scale benchmark comprising over 240k tampered images with image-level and pixel-level annotations. MLLM-Edit is constructed through a structured pipeline that combines diverse real-image collection, human-like prompt design, multi-source MLLM-based editing, and semi-automatic mask annotation. Specifically, we collect natural and text images from 30 sources, formulate prompts with target content, tampering type, and consistency constraints, generate forgeries using 18 representative open-source and closed-source MLLM-based editors, and obtain pixel-level tampering masks through a semi-automatic annotation pipeline. We further establish four evaluation protocols covering traditional editing, mask-guided editing, fully synthetic generation, and MLLM-based editing. Experiments show that existing IFDL methods degrade substantially on MLLM-based forgeries, especially in pixel-level localization, highlighting the need for dedicated benchmarks and methods.The project page is available at https://github.com/ZeqinYu/MLLM-Edit.
