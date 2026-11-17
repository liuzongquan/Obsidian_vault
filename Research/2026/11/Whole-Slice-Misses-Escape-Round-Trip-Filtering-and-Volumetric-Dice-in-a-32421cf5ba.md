---
title: "Whole-Slice Misses Escape Round-Trip Filtering and Volumetric Dice in a Source-Free Flow-Matching Segmenter"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18710"
tags: ["SymmAdapt", "分割漏检", "Dice"]
---

# Whole-Slice Misses Escape Round-Trip Filtering and Volumetric Dice in a Source-Free Flow-Matching Segmenter

审计无源流匹配分割器的两道质量门，发现往返过滤放行83.31%漏片，建议与体Dice并列报告漏片率。

[阅读原文](https://arxiv.org/abs/2611.18710)

## 内容

arXiv:2611.18710v1 Announce Type: new
Abstract: SymmAdapt, a source-free flow-matching segmentation pipeline, relies on two quality gates: a round-trip filter on pseudo-labels and volumetric Dice in evaluation. We audit both on 120 AMOS CT patients unseen in training and adaptation. The model often misses the spleen on whole slices, severely so in 30.0% of patients. The round-trip filter passes 83.31% of these lost slices, because its round trip reproduces the miss and the filter scores only organs present in the pseudo-label. Volumetric Dice depends on how much volume is missed, not where, and self-training leaves 96.5% of lost slices lost (96.6% on a second noise stream). A model-free repair, Chain-and-Fill, met all pre-registered endpoints on 119 further patients and could not be distinguished from SAM 2 propagation in severe-group gain, with 1/357 rather than 63/357 harmed patient-seed pairs. Reporting lost slices next to volumetric Dice makes the error visible at no cost.
