---
title: "GameVerse: A Minute-Scale Gameplay Dataset for Long-Horizon Interactive World Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37257"
tags: ["GameVerse", "长时程世界模型", "游戏数据集"]
---

# GameVerse: A Minute-Scale Gameplay Dataset for Long-Horizon Interactive World Modeling

发布GameVerse分钟级游戏视频数据集，含6.97万片段、1655小时，面向长时程交互世界模型。

[阅读原文](https://arxiv.org/abs/2610.37257)

## 内容

arXiv:2610.37257v3 Announce Type: replace
Abstract: Recent advances in interactive world models have made it possible to generate controllable, dynamic environments from action inputs. Yet current models struggle to maintain coherence beyond roughly one minute of rollout, a limitation rooted not in model capacity but in the scarcity of long-horizon training data. Existing gameplay video datasets typically consist of clips under ten seconds, with captions that describe whole clips in coarse and undifferentiated text, which is insufficient for controllable long-horizon generation. We address this with GameVerse, a minute-scale gameplay video dataset purpose-built for long-horizon interactive world modeling. GameVerse contains 69.7K clips spanning 1,655 hours and 349.6 million frames across diverse first- and third-person gameplay, including 1,358 hours of continuous two-minute sequences, an order of magnitude longer than prior datasets. Clips pass through a unified pipeline of scene-consistent segmentation, quality filtering, camera pose estimation, and event-based caption annotation. Each clip is paired with a temporally stable camera trajectory that remains coherent across minutes, together with captions that separate static scene context from dynamic foreground events and align to event boundaries rather than fixed time windows. Comprehensive analysis shows that GameVerse surpasses existing public datasets in scale, diversity, and annotation quality. Experiments further demonstrate that training on GameVerse substantially extends the temporal horizon of interactive world models.
