---
title: "FocusEarth: Where to Look and What to Preserve for Ultra-High-Resolution Remote Sensing VQA"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36278"
tags: ["FocusEarth", "遥感VQA", "视觉Token压缩"]
---

# FocusEarth: Where to Look and What to Preserve for Ultra-High-Resolution Remote Sensing VQA

FocusEarth联合选择源图区域与保留编码特征，在四个超高分辨率遥感VQA基准中三个排名第一。

[阅读原文](https://arxiv.org/abs/2611.36278)

## 内容

arXiv:2611.36278v1 Announce Type: new
Abstract: Ultra-high-resolution (UHR) remote sensing visual question answering (RS-VQA) requires interpreting fine-grained local details within their global spatial context under limited visual-token budgets. Region selection identifies where relevant evidence may lie, but does not determine which encoded features to retain when compressing the full scene. We propose FocusEarth, a training-free framework that couples where to look in the source image with what to preserve in the encoded visual representation. Entity and context descriptions derived from each question capture the objects of interest and their spatial relationships. Multiple frozen image-text encoders score full-region and local views of candidate source regions. Their scores are standardized and their regional distributions matched in entropy before fusion, allowing complementary responses to guide selection under a fixed region budget. The selected source regions are then mapped onto the encoded feature grid of a resized full-scene image. Their corresponding features are retained individually, while the remaining features are spatially aggregated, preserving selected evidence within a compact, spatially aligned representation. Across four UHR RS-VQA benchmarks, the method ranks first in overall accuracy on three. On MME-RealWorld-RS, it improves direct Qwen3-VL-8B inference by 13.80 percentage points while reducing visual-token count by 54.0% and answering-stage latency by 49.0%, with region scoring and selection precomputed offline. The code is available at https://github.com/sun-wanghao/FocusEarth.
