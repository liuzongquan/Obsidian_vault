---
title: "Canonical Color as a Lens into Concept Decodability in Vision Encoders and VLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.09124"
tags: ["视觉编码器", "概念可解码性", "规范色"]
---

# Canonical Color as a Lens into Concept Decodability in Vision Encoders and VLMs

以规范色为探针，发现灰度图像中仍可线性解码规范色并与物体识别相关，VLM后训练显著改变其可解码性。

[阅读原文](https://arxiv.org/abs/2609.09124)

## 内容

arXiv:2609.09124v2 Announce Type: replace-cross
Abstract: Visual encoders construct a representation of the image input for Vision-Language models. How much conceptual, as opposed to immediately visible, information does this representation contain? We use canonical color as a controlled test case to ask whether vision encoders make canonical-color information linearly accessible, even when color is removed from the input image. We construct a dataset of objects with canonical colors, and probe vision encoders for both color and object identity using color and grayscale images. We find that canonical color remains decodable from grayscale images, and is tied to predicted object identity, indicating a conceptual link. Extending this analysis to full VLMs, we find that VLM post-training can have a surprisingly large effect on color decodability in the vision encoder. Overall, canonical color provides a usefully controllable lens for tracing object-level conceptual semantic information in vision encoders and VLMs.
