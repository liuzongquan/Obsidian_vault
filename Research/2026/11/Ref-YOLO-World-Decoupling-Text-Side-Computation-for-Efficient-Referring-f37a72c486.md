---
title: "Ref-YOLO-World: Decoupling Text-Side Computation for Efficient Referring Expression Comprehension on Edge Devices"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27756"
tags: ["Ref-YOLO", "指代理解", "端侧推理"]
---

# Ref-YOLO-World: Decoupling Text-Side Computation for Efficient Referring Expression Comprehension on Edge Devices

提出Ref-YOLO-World，解耦只依赖指代表达的文本计算并跨帧复用，RefCOCOg达81.29% Acc@0.5，iPhone 15 Pro上15.73 FPS。

[阅读原文](https://arxiv.org/abs/2611.27756)

## 内容

arXiv:2611.27756v1 Announce Type: new
Abstract: Many high-accuracy referring expression comprehension (REC) methods produce image-dependent multimodal representations. These representations must be recomputed for every video frame, even when the referring expression remains unchanged. Fast open-vocabulary detectors such as YOLO-World instead pre-encode text once and reuse it throughout the stream. However, encoding each referring expression as a single embedding prevents explicit token-level correspondence. We propose Ref-YOLO-World, which separates text-side computation that depends only on the referring expression from image processing and reuses its outputs across frames. Two lightweight modules inject cached per-token text features into YOLO-World's detection path. Ref-YOLO-World achieves 81.29% Acc@0.5 on RefCOCOg val, the highest among REC models with a decoupled text branch, and consistently outperforms a fine-tuned YOLO-World. Precomputation reduces per-image inference time by 18.5%, yielding 47.0 FPS. A Core ML version runs at 15.73 FPS on an iPhone 15 Pro, demonstrating efficient on-device REC. Code is available at https://github.com/sakusaku3939/Ref-YOLO-World.
