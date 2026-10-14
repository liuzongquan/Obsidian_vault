---
title: "Efficient Scene-Text Refinement via Pixel-Space Grouped Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18284"
tags: ["PixText", "场景文字修正", "像素空间生成"]
---

# Efficient Scene-Text Refinement via Pixel-Space Grouped Image Generation

提出PixText仅生成目标区域修正文字，精确目标字符OCR准确率达94.66%。

[阅读原文](https://arxiv.org/abs/2610.18284)

## 内容

arXiv:2610.18284v1 Announce Type: new
Abstract: Generated images often have coherent layouts and visual content, yet local errors in small text and complex characters still limit their readability and practical use. Scene-text refinement requires accuracy, preservation, and efficiency. Existing methods based on variational autoencoders (VAEs) can lose fine strokes during reconstruction, while full-image editing can shift background colors. In this work, we introduce PixText, a model that formulates local text refinement as grouped image generation in pixel space. Conditioned on the original image, PixText generates only the target regions, preserves unedited content, and uses MeanFlow for four-step generation. We further introduce Text Refinement Bench to evaluate text correction and image preservation in generated images. On this benchmark, PixText achieves 83.06% glyph pass and 94.66% exact target-character OCR accuracy, versus 36.77% and 52.31% for the strongest baseline. Its four-step MeanFlow variant retains an 81.84% pass rate with less than one GPU-second of amortized generation cost per image.
