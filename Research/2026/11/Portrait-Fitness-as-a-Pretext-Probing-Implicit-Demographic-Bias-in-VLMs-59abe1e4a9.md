---
title: "Portrait Fitness as a Pretext: Probing Implicit Demographic Bias in VLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21403"
tags: ["VLM偏见", "人脸人口统计", "公平性审计"]
---

# Portrait Fitness as a Pretext: Probing Implicit Demographic Bias in VLMs

构建9000张平衡虚构人像数据集与广告选角协议，审计16个VLM，发现各族群间差异多数达到统计显著。

[阅读原文](https://arxiv.org/abs/2611.21403)

## 内容

arXiv:2611.21403v1 Announce Type: new
Abstract: We audit face-related bias in VLMs using BALPORTRAITS, a new balanced dataset of 9,000 fictional portraits across ethnicity, gender, and age segments. Sixteen VLMs estimate portrait fitness scores for occupations, brands, activities, and banking or insurance products within an advertising-casting framework designed to avoid direct inference of protected attributes. Item-level estimations are aggregated with scenario-specific prestige scores to compare rankings across demographic groups. While the magnitude and direction of these biases vary across scenarios, model families, and demographic dimensions, with age, ethnicity, and gender contributing differently depending on the task, we find demographic dispersion across all evaluated models, with a majority of pairwise segment differences reaching statistical significance. This study introduces a controlled protocol to assess implicit face-related associations and demonstrates that single-scenario or single-attribute audits are insufficient.
