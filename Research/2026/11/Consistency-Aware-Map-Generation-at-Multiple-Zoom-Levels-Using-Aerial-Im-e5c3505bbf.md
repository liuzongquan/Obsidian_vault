---
title: "Consistency-Aware Map Generation at Multiple Zoom Levels Using Aerial Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19576"
tags: ["多级地图", "航拍图像", "一致性生成"]
---

# Consistency-Aware Map Generation at Multiple Zoom Levels Using Aerial Image

提出从航拍图像生成多缩放级别且内容一致地图的框架，并构建MLM数据集。

[阅读原文](https://arxiv.org/abs/2611.19576)

## 内容

arXiv:2611.19576v1 Announce Type: new
Abstract: The multi-level tiled map service is widely used and serves as a kind of digital infrastructure. These map tiles are usually rendered from vector data, whose update needs to walk or drive with professional equipment to check every points of interest. This leads to inconvenience and expensive cost in timely updating maps. Compared with vector data, aerial images are much easier and cheaper to obtain. In this paper, we propose a novel multi-level map generation framework that can automatically generate accurate and consistent maps with multiple zoom levels from aerial images. It consists of a level-aware map generator and a consistency-aware map generator. The level-aware map generator is able to generate accurate initial maps with realistic details for each zoom level. The consistency-aware map generator regards initial maps at each zoom level as a sequence and builds the connection between them, so as to guarantee content consistency between maps at different zoom levels. Furthermore, we collect a large-scale high-quality dataset called Multi-Level Map (MLM) for map generation at multiple zoom levels. Experiments on our MLM dataset show that our method outperforms previous state-of-the-art map generation methods on both comprehensive quantitative metrics and perceptual quality.
