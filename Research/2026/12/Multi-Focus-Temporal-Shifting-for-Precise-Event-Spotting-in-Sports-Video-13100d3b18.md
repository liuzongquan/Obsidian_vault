---
title: "Multi-Focus Temporal Shifting for Precise Event Spotting in Sports Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.07381"
tags: ["MFS", "事件检测", "乒乓球数据集"]
---

# Multi-Focus Temporal Shifting for Precise Event Spotting in Sports Videos

提出轻量即插即用多焦点时间偏移模块MFS，增强2D骨干的短长时依赖，并发布含4800+事件的乒乓球PES基准。

[阅读原文](https://arxiv.org/abs/2507.07381)

## 内容

arXiv:2507.07381v4 Announce Type: replace
Abstract: Precise Event Spotting (PES) in sports videos requires frame-level recognition of fine-grained actions from single-camera footage. Existing PES models typically incorporate lightweight temporal modules such as the Gate Shift Module (GSM) or the Gate Shift Fuse to enrich 2D CNN feature extractors with temporal context. However, these modules are limited in both temporal receptive field and spatial adaptability. We propose Multi-Focus Temporal Shifting Module (MFS) that enhances GSM with multi-scale temporal shifts and Group Focus Module, enabling efficient modeling of both short and long-term dependencies while focusing on salient regions. MFS is a lightweight, plug-and-play module that integrates seamlessly with diverse 2D backbones. To further advance the field, we introduce the Table Tennis Australia dataset, the first PES benchmark for table tennis containing over 4,800 precisely annotated events. Extensive experiments across five PES benchmarks demonstrate that MFS consistently improves performance with minimal overhead, achieving leading results among lightweight methods (+4.09 mAP, 45 GFLOPs).
