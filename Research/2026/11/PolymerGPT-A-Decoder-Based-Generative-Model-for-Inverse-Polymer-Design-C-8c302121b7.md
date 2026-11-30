---
title: "PolymerGPT: A Decoder-Based Generative Model for Inverse Polymer Design Conditioned on Properties and Scaffolds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.01431"
tags: ["PolymerGPT", "聚合物逆设计", "性质条件生成"]
---

# PolymerGPT: A Decoder-Based Generative Model for Inverse Polymer Design Conditioned on Properties and Scaffolds

提出仅解码器生成模型PolymerGPT，以最多37项性质目标与骨架为条件生成聚合物重复单元，五性质设计演示中候选与目标接近。

[阅读原文](https://arxiv.org/abs/2608.01431)

## 内容

arXiv:2608.01431v2 Announce Type: replace
Abstract: Polymer property prediction and inverse generative design targeting desired properties are important components of machine learning-assisted polymer design. Inverse design is particularly challenging when candidate materials must meet several property requirements. In this paper, we present PolymerGPT, a decoder-only generative pre-trained transformer (GPT) model that generates polymer repeat units conditioned on property targets and, optionally, a specified scaffold. The model incorporates property information into the generative process through learned conditioning prefixes and accepts up to 37 property inputs. We evaluate unconditional, property-conditioned, and scaffold-conditioned generation, as well as the effects of model size, training-set size, and generation size. PolymerGPT achieves superior performance for conditional and unconditional generations while usually maintaining high validity, uniqueness, and novelty. In a five-property design demonstration, we specify targets for glass-transition temperature, bulk and chain electronic band gaps, electron affinity, and crystallinity, while setting the remaining 32 property inputs to their training-set means. Top generated candidates show close agreement with the five targets according to surrogate predictions. The conditioning framework can be extended to investigate additional property combinations.
