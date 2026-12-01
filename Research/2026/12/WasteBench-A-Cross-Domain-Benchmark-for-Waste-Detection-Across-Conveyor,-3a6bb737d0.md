---
title: "WasteBench: A Cross-Domain Benchmark for Waste Detection Across Conveyor, Litter, Aerial and Water Domains"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39536"
tags: ["WasteBench", "垃圾检测", "跨域基准"]
---

# WasteBench: A Cross-Domain Benchmark for Waste Detection Across Conveyor, Litter, Aerial and Water Domains

提出WasteBench统一六个垃圾检测数据集和五个评估设置，发现闭集检测器跨数据集仅保留18%至48%域内mAP。

[阅读原文](https://arxiv.org/abs/2611.39536)

## 内容

arXiv:2611.39536v1 Announce Type: new
Abstract: Public datasets for waste detection are numerous but fragmented, and a detector is usually trained and tested on a single one of them. This hides how much accuracy a detector loses when it is moved to another sorting plant or to another type of scene, and what it costs to run. In this paper, we present WasteBench, a benchmark that unifies six public datasets from four domains, industrial conveyors, litter in the wild, aerial images and inland water, under a shared two-level taxonomy (waste versus background, and five material classes) with fixed splits. WasteBench defines five evaluation settings, from in-domain training to zero-shot and few-shot transfer, and applies them to three closed-set detectors, three open-vocabulary detectors and two vision-language models, together with their latency, memory and energy. The gap between datasets is severe: on average, a closed-set detector trained on one dataset keeps 18-48% of its in-domain mean average precision (mAP@0.5) on the others, and conveyor datasets from different plants transfer only slightly better than different domains. Without target labels, the best open-vocabulary detector, OWLv2-Base, reaches a mean mAP@0.5 of 0.424, between YOLO26-s (0.368) and RF-DETR-small (0.453) trained on the other five datasets, at 24 times the GPU latency of YOLO26-s. Fine-tuning on 100 labeled images of the target dataset recovers 77-93% of the in-domain accuracy. A detector moved to a new facility or monitoring site should therefore be planned together with a small local labeling effort. The taxonomy, splits and loaders are available at https://github.com/Bekhouche/WasteBench.
