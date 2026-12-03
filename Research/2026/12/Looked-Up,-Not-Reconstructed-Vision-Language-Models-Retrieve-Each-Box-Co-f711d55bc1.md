---
title: "Looked Up, Not Reconstructed: Vision-Language Models Retrieve Each Box Coordinate at Its Own Decoding Steps"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03683"
tags: ["VLM", "边界框坐标", "视觉编码器"]
---

# Looked Up, Not Reconstructed: Vision-Language Models Retrieve Each Box Coordinate at Its Own Decoding Steps

分析15个视觉语言模型发现边界框坐标在逐位书写时从视觉编码器读取，而非预先重建，并据此检测错误框。

[阅读原文](https://arxiv.org/abs/2612.03683)

## 内容

arXiv:2612.03683v1 Announce Type: new
Abstract: Vision-language models (VLMs) write a bounding box as plain text, yet how each coordinate is produced remains unclear. Existing work assumes that the box is determined before writing and that coordinates come from an image grid reconstructed from the model's position ids. Intervening only during one coordinate's decoding steps, across fifteen models from four families, we find that neither holds. First, each coordinate is determined as it is written: moving its edge in the pixels shifts the coordinate when shown during those steps, not before, overriding a coarse earlier draft; the precise edge is read while it is written. Second, coordinates are read from the vision encoder, not reconstructed by the language model: with pixels fixed, shifting the vision encoder's positional encoding moves the coordinate as predicted, whereas shifting the language model's position ids leaves it unchanged. While writing a coordinate, attention keys find the edge token by its visual features and values read its position. Pre-decoding attention therefore finds the object but misses its edges, and many wrong edges arise when attention lands on the wrong token; whether a coordinate is accurate thus hinges on this search. Comparing where attention lands with the written coordinate flags failed boxes without the ground-truth box at test time (+0.09-0.12 AUROC over digit confidence), and re-encoding the 30% most suspicious boxes on a finer grid recovers 42-50% of the full Acc@0.9 gain.
