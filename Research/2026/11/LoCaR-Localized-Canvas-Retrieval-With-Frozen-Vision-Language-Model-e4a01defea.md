---
title: "LoCaR: Localized Canvas Retrieval With Frozen Vision-Language Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22131"
tags: ["LoCaR", "局部检索", "视觉语言模型"]
---

# LoCaR: Localized Canvas Retrieval With Frozen Vision-Language Model

论文提出免训练局部化图文检索框架LoCaR，用SAM2区域提议并发布LOCFG基准。

[阅读原文](https://arxiv.org/abs/2611.22131)

## 内容

arXiv:2611.22131v1 Announce Type: new
Abstract: Whole image embeddings can under represent small objects and local attributes that distinguish relevant images for localized queries. We present LoCaR, a training free framework for localized text to image retrieval with frozen vision language models. LoCaR constructs and utilizes independent proposals (SAM2) focusing on the object so as to get a more localized representation that independently encodes each region using the frozen visual encoder. We further study paired-support adaptation as an optional residual that uses matched text region exemplars without updating the underlying encoders. We also introduce LOCFG, a Visual Genome derived benchmark designed to evaluate localized retrieval for smaller and more challenging referents. Across several vision language backbones, our results show that improving the region representation itself is the main source of gain.
