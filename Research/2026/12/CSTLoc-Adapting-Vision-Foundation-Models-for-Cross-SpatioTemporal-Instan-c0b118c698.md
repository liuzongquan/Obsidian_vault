---
title: "CSTLoc: Adapting Vision Foundation Models for Cross-SpatioTemporal Instance Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00631"
tags: ["CSTLoc", "跨时空定位", "可见光红外"]
---

# CSTLoc: Adapting Vision Foundation Models for Cross-SpatioTemporal Instance Localization

构建可见光到红外跨时空实例定位基准CSTLoc，提出模板对比身份适配器，PCK@0.5max达0.5543。

[阅读原文](https://arxiv.org/abs/2612.00631)

## 内容

arXiv:2612.00631v1 Announce Type: new
Abstract: Vision foundation models provide transferable representations, but their generic similarity is not optimized for cross-modal instance identity. We study visible-to-infrared instance localization: given a visible crop from one time, the goal is to localize the same individual in an infrared full frame from another time amid same-category distractors. We construct CSTLoc (Cross-SpatioTemporal Localization), a benchmark of 117 instances with per-frame distractor annotations, difficulty grades, and seen/unseen splits, evaluated by the percentage of correct keypoints (PCK). Using frozen DINOv2 and InfMAE backbones, we decompose the task into spatial proposal generation and candidate-level identity verification. The locator already achieves a PCK-oracle@20 of 0.8513; candidate selection is the principal remaining error. We therefore introduce a Template-Contrastive Identity Adapter (TCIA), which applies role-specific LoRA to frozen DINOv2 features and learns identity discrimination from same-scene distractors and mismatched templates. On 327,772 test pairs, Ours reaches a pair-macro PCK@0.5max of 0.5543, 34.3 percentage points above the strongest direct-transfer baseline (Grounding DINO) and 18.7 above the supervised simple-fusion front end. On the hard subset, TCIA reduces background misses from 21.3% to 10.0% and cuts temporal-separation decay from 13.1 to 7.0 percentage points. These results identify candidate-level identity adaptation as key to transferring foundation models to cross-spatiotemporal instance localization. Code and the CSTLoc dataset will be publicly available at https://github.com/ChangExplorer/CSTLoc.
