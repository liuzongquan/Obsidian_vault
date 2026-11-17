---
title: "Streaming across viewing conditions - The effect of viewing distance and display luminance on video quality"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20226"
tags: ["视频质量", "HDR-VDC", "观看条件"]
---

# Streaming across viewing conditions - The effect of viewing distance and display luminance on video quality

构建4K HDR流式失真视频质量数据集，提出融合显示模型与透视缩放的预处理框架，使35个质量指标适配观看距离与亮度。

[阅读原文](https://arxiv.org/abs/2611.20226)

## 内容

arXiv:2611.20226v1 Announce Type: cross
Abstract: The visibility of streamed video distortions is affected by the user's display and viewing conditions, such as their display's luminance or the viewing distance. Distortions become less visible at lower luminance levels or farther viewing distances. However, most image and video quality metrics assume fixed optimal display and viewing conditions, making them insensitive to the viewing conditions. In this work, we demonstrate how existing metrics can be adapted to account for both factors and compare such an adaptation with the metrics that natively model viewing conditions. First, we collected a new video quality dataset, HDR-VDC, which contains streaming distortions in 4K HDR videos. The dataset consists of 12 4K and 4 FHD HDR source video content, each distorted with AV1 encoding and Lanczos upscaling from a lower resolution. The quality loss due to the distortions was measured at two viewing distances, corresponding to 60 and 120 pixels per visual degree, and two display mean luminance levels, varying by a factor of 8 in terms of luminance. Next, we developed a pre-processing framework that lets us adapt many quality metrics so that they can evaluate content across the viewing distances and luminance levels. The framework employs a display model and perceptually uniform encoding, PU21, to account for the effect of display luminance, and perspective projection scaling (PPS) to account for the effect of viewing distance. We used the framework to compare the performance of 35 state-of-the-art metrics. This allowed us to identify a selection of existing quality metrics that can be effectively adapted to account for the viewing conditions.
