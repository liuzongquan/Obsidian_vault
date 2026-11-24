---
title: "PinGround: Pinning Queries to Points for Parallel Grounding in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30304"
tags: ["PinGround", "并行定位", "视觉语言模型"]
---

# PinGround: Pinning Queries to Points for Parallel Grounding in Vision-Language Models

PinGround将查询锚定为点并并行解码实例，密集场景提速21.9倍且F1接近顺序解码。

[阅读原文](https://arxiv.org/abs/2611.30304)

## 内容

arXiv:2611.30304v1 Announce Type: new
Abstract: Vision-language models (VLMs) can localize through their text interface, grounding open-vocabulary objects, complex referring expressions, text lines and layout regions with strong semantic understanding. They write the boxes one after another as a single sequence, although the instances of a query, unlike the words of a sentence, form an unordered set with no sequential dependence. The number of decoding steps therefore grows with the number of instances, which makes dense scenes the most expensive. Decoding the instances in parallel avoids this growth, but streams that cannot see each other duplicate some instances and miss others. We propose \method, which writes a single point into each query as a spatial anchor and asks for the matching instance nearest to that point within a local radius, or \none. Given the image, the anchored queries are independent, so they are decoded in parallel as leaves of a prefix tree that shares the image and the query, and the model is trained on the same tree. Coarse-to-fine anchors refine only the regions where instances are found, duplicate suppression keeps one box per instance, and set-level reinforcement learning optimizes the set F1. Only the prompt and the attention mask change, not the architecture. On three different VLMs and 12 benchmarks covering detection, OCR, layout and referring, \method is at most 5.5 F1 below sequential decoding trained on the same data, while its speedup grows with instance density and reaches 21.9$\times$ on dense scenes.
