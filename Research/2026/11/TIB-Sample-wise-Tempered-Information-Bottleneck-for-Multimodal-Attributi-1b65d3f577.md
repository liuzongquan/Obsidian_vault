---
title: "TIB: Sample-wise Tempered Information Bottleneck for Multimodal Attribution beyond Alignment Assumption"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12997"
tags: ["TIB", "信息瓶颈", "多模态归因"]
---

# TIB: Sample-wise Tempered Information Bottleneck for Multimodal Attribution beyond Alignment Assumption

分析信息瓶颈归因在语义错配下的过度收缩问题，提出按样本可靠性调节的TIB框架。

[阅读原文](https://arxiv.org/abs/2611.12997)

## 内容

arXiv:2611.12997v1 Announce Type: cross
Abstract: Multimodal (e.g. vision-language, in this work) attribution aims to interpret the models without access to ground-truth explanatory supervision. Existing multimodal attribution methods typically rely on paired modalities as proxy supervision, implicitly assuming that image-text pairs are semantically aligned. Information bottleneck (IB)-based attribution methods follow this general paradigm and instantiate it through a global sufficiency-compression objective. In realistic multimodal datasets, however, this assumption is frequently violated due to partial semantic misalignment and unreliable cross-modal correspondences. Through theoretical analysis, we show that, under such misalignment, information-bottleneck-based attribution objectives exhibit a structural limitation: by assuming equal reliability across all proxy supervision signals, they induce posterior over-contraction and forced explanations. To address this issue, we propose TIB, a sample-wise Tempered Information Bottleneck framework that adaptively modulates attribution strength according to cross-modal reliability, without assuming semantic alignment. Extensive experiments on controlled benchmarks and large-scale datasets show the effectiveness of the proposed approach, while also validating the identified failure mode.
