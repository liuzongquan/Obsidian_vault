---
title: "WebOverlay: High-Throughput Vision-Only Distillation for Extreme Aspect-Ratio Web Overlay Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41037"
tags: ["网页浮层检测", "视觉蒸馏", "动态切块"]
---

# WebOverlay: High-Throughput Vision-Only Distillation for Extreme Aspect-Ratio Web Overlay Detection

提出WebOverlay纯视觉检测器，用动态切块与比例感知边界裁定处理极端长宽比网页渲染，吞吐远超专有多模态大模型方案。

[阅读原文](https://arxiv.org/abs/2610.41037)

## 内容

arXiv:2610.41037v1 Announce Type: cross
Abstract: Web overlays, such as cookie consent banners, newsletter prompts, and age gates, obstruct automated web crawlers and degrade downstream document representations. While proprietary multimodal Large Language Models (MLLMs) can accurately identify overlays, their latency and inference cost preclude web-scale ingestion. Conversely, lightweight vision models struggle with full-page renderings characterized by extreme vertical aspect ratios, where standard isotropic resizing collapses critical text features and causes false positives. In this work, we present WebOverlay, a high-throughput vision-only detector trained via distillation from a frontier vision-language teacher. We establish a dynamic tiling strategy that partitions extreme aspect-ratio web renders into aspect-preserving patches with spatial overlap, coupled with an aspect-ratio-aware boundary adjudication mechanism to eliminate boundary artifacts. To eliminate cross-modal latency overheads, our student model relies purely on visual cues, bypassing DOM tree parsing. WebOverlay significantly outperforms DOM-based heuristics and achieves competitive precision and recall against heavy proprietary MLLM baselines while delivering multiple orders of magnitude higher throughput and substantially reduced deployment costs.
