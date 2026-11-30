---
title: "Niche vs. Clich\\'e: Grounded Visual Discovery of Design Motifs at a Century Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36503"
tags: ["设计母题", "VLM定位", "DINOv3"]
---

# Niche vs. Clich\'e: Grounded Visual Discovery of Design Motifs at a Century Scale

提出结合VLM定位与判别式挖掘的方法，从百年海报和专辑封面中提取3037个可解释设计母题检测器。

[阅读原文](https://arxiv.org/abs/2611.36503)

## 内容

arXiv:2611.36503v1 Announce Type: new
Abstract: Large design collections use a repeated vocabulary of visual motifs that can appear in different contexts and styles. This paper introduces a methodology to extract grounded detectors of visual design motifs from century-long datasets of 160,742 posters from 1888 to 2027 and 4,671,234 album covers from 1860 to 2026. Our key idea is to pair a VLM-grounding strategy with standard discriminative mining [45], built on top of powerful self-supervised features. Given dense clusters provided by DBSCAN on DINOv3 [44] features, the VLM names each cluster from its most typical posters, keeps the posters that show the name, and iteratively grows a linear SVM detector, adding only posters the VLM validates. This yields 3,037 named detectors holding 91,265 posters, providing better coverage and more specificity than other methods, as also evaluated on a small set of ground truth motifs. Our grounded motif detectors allow the tracking of design trends through time, genre, as well as enable the discovery of design outliers. Data, code and interactive figures are available at https://niche-cliche.github.io.
