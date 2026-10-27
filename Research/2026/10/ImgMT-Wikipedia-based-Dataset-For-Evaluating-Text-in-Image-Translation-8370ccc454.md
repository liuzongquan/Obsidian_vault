---
title: "ImgMT: Wikipedia-based Dataset For Evaluating Text-in-Image Translation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35416"
tags: ["ImgMT", "图文翻译", "多语言基准"]
---

# ImgMT: Wikipedia-based Dataset For Evaluating Text-in-Image Translation

发布从维基共享资源本地化SVG图挖掘的ImgMT图文翻译数据集，含3.56万对齐图像对、129种语言，并提出多层次评测协议。

[阅读原文](https://arxiv.org/abs/2610.35416)

## 内容

arXiv:2610.35416v1 Announce Type: new
Abstract: Text-in-image translation aims to translate all textual content embedded in an image. In Text Image Translation (TIT), the output is translated text; In-Image Machine Translation (IIMT) additionally renders the translation back into the image. We introduce ImgMT, a massively multilingual dataset and benchmark mined from localized SVG illustrations on Wikimedia Commons, focusing on diagrams, maps, and infographics. ImgMT contains 35,612 aligned image pairs grouped into 1,855 image sets, spanning 129 languages, 20+ writing systems, and 4,886 language pairs.
We propose a multi-level evaluation protocol that measures source-side text-region detection and OCR accuracy alongside target-side translation quality. We benchmark several multimodal large language models and a dedicated TIT system in English->X and X->English settings, and find that the source language and writing system substantially affect TIT quality. Finally, we show that ImgMT is not well suited for isolating the contribution of visual information in multimodal translation.
