---
title: "GeoCloak: Defending Against Geolocation Reasoning in Multimodal Language Models via Perceptual Image Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26987"
tags: ["GeoCloak", "地理定位推理", "图像隐私"]
---

# GeoCloak: Defending Against Geolocation Reasoning in Multimodal Language Models via Perceptual Image Editing

提出GeoCloak，用多模态模型定位地理线索并做局部语义编辑，显著降低多个模型的行政区级定位准确率且画质损失更小。

[阅读原文](https://arxiv.org/abs/2611.26987)

## 内容

arXiv:2611.26987v1 Announce Type: cross
Abstract: Multimodal large language models can infer sensitive geographic information from ordinary images by combining visual, textual, architectural, and environmental cues. This capability creates a privacy risk: users may reveal fine-grained location information even when explicit metadata such as GPS tags has been removed. We study this problem as geolocation inference in multimodal language models and present GeoCloak, a cue-aware perceptual editing framework for reducing location leakage from shared images. GeoCloak uses an accessible multimodal model as a proxy to identify geolocation-relevant cues, localizes high-impact regions through object grounding, and applies localized semantic edits designed to disrupt downstream geolocation predictions while preserving the overall scene content. Experiments on street-level image datasets show that GeoCloak substantially reduces administrative-level geolocation accuracy across multiple multimodal models, while maintaining automatic perceptual-quality scores closer to those of the original images than pixel-level perturbation baselines. These results suggest that cue-level semantic editing is a promising direction for reasoning-based visual privacy, while also highlighting open challenges in deployment cost, semantic plausibility, and adaptive evaluation.
