---
title: "Video-Language Entailment for Video Similarity Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24786"
tags: ["VICE", "视频相似度", "视频-语言蕴含"]
---

# Video-Language Entailment for Video Similarity Estimation

提出双分支框架VICE，以视频-文本蕴含判断度量概念级视频相似度，在ConViS-Bench与StepDiff上优于双视频同时输入方法。

[阅读原文](https://arxiv.org/abs/2610.24786)

## 内容

arXiv:2610.24786v1 Announce Type: new
Abstract: Comparing videos to assess their semantic similarity remains a challenging task for current Large Multimodal Models (LMMs), which are primarily trained with single-video objectives. While most prior works have focused on computing global similarity, recent studies have introduced the more challenging problem of concept-based similarity, which measures how similar two videos are with respect to specific concepts (e.g., activity, location). However, no dedicated approaches have yet leveraged LMMs to explicitly address this task. In this paper, we aim to fill this gap introducing Video Caption Entailment for video similarity estimation (VICE): a dual-branch design that leverages LMMs for cross-video reasoning. Each branch jointly processes one video and the caption of the other, measuring their alignment for a specific concept via video-language entailment. The outputs from both branches are fused to produce a final similarity score, along with a textual explanation of the model reasoning. This approach leverages the model's native single-video understanding while enabling fine-grained comparative reasoning between video and text. Experiments on ConViS-Bench and StepDiff show that VICE outperforms models that process both videos simultaneously, highlighting the promise of single-video reasoning for concept-based similarity estimation.
