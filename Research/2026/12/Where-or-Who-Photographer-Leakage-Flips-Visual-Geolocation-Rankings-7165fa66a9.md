---
title: "Where or Who? Photographer Leakage Flips Visual Geolocation Rankings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38924"
tags: ["摄影师泄漏", "图像地理定位", "基准偏差"]
---

# Where or Who? Photographer Leakage Flips Visual Geolocation Rankings

发现地理定位基准中多数测试图出自参考数据里的同一摄影师，去泄漏后三国准确率降26.6%至39.0%且排名翻转。

[阅读原文](https://arxiv.org/abs/2611.38924)

## 内容

arXiv:2611.38924v1 Announce Type: new
Abstract: Visual geolocation benchmarks measure whether a model can infer where a photo was taken, a capability that powers applications and threatens location privacy. However, we find that most of them also reward recognizing who took the photo. Specifically, in these benchmarks, 55.95% to 98.24% of test images come from photographers who also appear in the reference data (training and retrieval images). To measure this photographer leakage, we build photographer-disjoint reference data for OpenStreetView-5M (OSV-5M) and YFCC4k, each with a size-matched random control. On OSV-5M, separating photographers lowers the country accuracy of three methods spanning generation, retrieval, and classification by 26.62% to 39.01% relative to the control, whereas the control itself changes it by at most 1.24%. As a result, rankings flip on both benchmarks, as the previously top-ranked methods (PLONK and GeoRanker) fall to fourth and third, respectively, while two zero-shot vision-language models rise to first and second. Moreover, attribution shows that the analyzed retrieval methods prefer images of the query's own photographer over other photographers' images with the same DINOv2 similarity and distance. Hence, standard benchmark rankings partly reflect who took a photo rather than where it was taken, which misleads model selection and understates the location privacy risk of zero-shot vision-language models relative to specialized methods. To support geolocation evaluation without photographer leakage, we release photographer-disjoint benchmark (WoW-PD) splits (https://huggingface.co/datasets/TrustAIRLab/WoW-PD ).
