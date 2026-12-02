---
title: "SegAnyFruit: Learning Generalizable and Edge Deployable Fruit Instance Segmentation at Scale"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25475"
tags: ["SegAnyFruit", "水果分割", "边缘部署"]
---

# SegAnyFruit: Learning Generalizable and Edge Deployable Fruit Instance Segmentation at Scale

提出SegAnyFruit蒸馏框架，零样本平均mask AP50:95达69.06且可边缘部署。

[阅读原文](https://arxiv.org/abs/2611.25475)

## 内容

arXiv:2611.25475v2 Announce Type: replace
Abstract: Deploying fruit instance segmentation in real agricultural settings requires generalizing across unseen species, orchards, and imaging conditions under strict onboard compute and annotation budgets. We introduce SegAnyFruit (SAF), a data construction and progressive training framework that distills foundation-model priors into lightweight, prompt-free segmenters. SAF combines generic mask pre-training, broad mid-training on automatically annotated web imagery from our curated WebFruits dataset, and human-verified agricultural refinement post-training on PaperFruits, together spanning 733K images and 9.66M whole-fruit masks across 165 fruit types. Across seven benchmarks, zero-shot SAF-RF-DETR-XL reaches 69.06 average mask AP50:95 (+4.76 over SAM 3) while remaining deployable on edge devices. SAF initialization also boosts few-shot to full-shot adaptation across five agricultural domains while mitigating catastrophic forgetting. Finally, we systematically analyze training stages, data scale, model capacity, and generative augmentation, and validate our pipeline's transferability to underwater, cell, and human segmentation. We will release our datasets, code, and SAF models.
