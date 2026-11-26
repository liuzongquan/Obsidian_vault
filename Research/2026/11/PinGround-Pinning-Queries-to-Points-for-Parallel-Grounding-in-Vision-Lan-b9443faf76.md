---
title: "PinGround: Pinning Queries to Points for Parallel Grounding in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30304"
tags: ["PinGround", "视觉定位", "并行解码"]
---

# PinGround: Pinning Queries to Points for Parallel Grounding in Vision-Language Models

把查询锚定为点并并行解码，用前缀树共享图像与查询，密集场景加速最高21.9倍，F1仅比顺序解码低5.5以内。

[阅读原文](https://arxiv.org/abs/2611.30304)

## 内容

arXiv:2611.30304v2 Announce Type: replace
Abstract: Vision-language models (VLMs) can localize through their text interface, grounding open-vocabulary objects, complex referring expressions, text lines and layout regions with strong semantic understanding. They write the boxes one after another as a single sequence, although the instances of a query, unlike the words of a sentence, form an unordered set with no sequential dependence. The number of decoding steps therefore grows with the number of instances, which makes dense scenes the most expensive. Decoding the instances in parallel avoids this growth, but streams that cannot see each other duplicate some instances and miss others. We propose PinGround, which writes a single point into each query as a spatial anchor and asks for the matching instance nearest to that point within a local radius, or None. Given the image, the anchored queries are independent, so they are decoded in parallel as leaves of a prefix tree that shares the image and the query, and the model is trained on the same tree. Coarse-to-fine anchors refine only the regions where instances are found, duplicate suppression keeps one box per instance, and set-level reinforcement learning optimizes the set F1. Only the prompt and the attention mask change, not the architecture. On three different VLMs and 12 benchmarks covering detection, OCR, layout and referring, PinGround is at most 5.5 F1 below sequential decoding trained on the same data, while its speedup grows with instance density and reaches 21.9$\times$ on dense scenes.
