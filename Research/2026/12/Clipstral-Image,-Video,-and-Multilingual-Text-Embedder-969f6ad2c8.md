---
title: "Clipstral: Image, Video, and Multilingual Text Embedder"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40240"
tags: ["Clipstral", "多模态嵌入", "原生分辨率"]
---

# Clipstral: Image, Video, and Multilingual Text Embedder

发布1.2B开源双编码器Clipstral，在37个图像视频零样本基准上成为最强检索模型。

[阅读原文](https://arxiv.org/abs/2611.40240)

## 内容

arXiv:2611.40240v1 Announce Type: cross
Abstract: Embedding images, videos and text in a shared space enables retrieval, curation and zero-shot classification over large media collections. Real collections are heterogeneous, with images and videos across a wide range of resolutions and descriptions that can be long and multilingual. Yet, no compact open model excels at both retrieval and classification across this full range. We introduce Clipstral, a 1.2B open-weight dual encoder built for this setting. The vision tower is a vision transformer that can process images at their native resolution and aspect ratio, and extends to video through a lightweight spatio-temporal encoder that attends jointly to the patch tokens of all frames; the text tower embeds text of any length in many languages. Under one zero-shot protocol covering 37 image and video benchmarks at four resolutions, we compare Clipstral with 13 open-weight encoders up to 4B parameters. Clipstral is the strongest image and video retriever, leading on long-caption and multilingual retrieval, and ranks second on image and video classification, behind models 1.7-2x larger. Accuracy holds across all tested resolutions (224-1036 px), and the model pushes the accuracy-size Pareto frontier for image and video classification and retrieval. We also introduce V\*-classification, a zero-shot benchmark of small details in native high-resolution images. On full images, every evaluated model scores within 10 points of chance on this benchmark, exposing fine-detail recognition as an open problem. The model weights, inference code and benchmark are released under an open license.
