---
title: "PRIMA: Multi-Image Vision-Language Models for Reasoning Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2412.15209"
tags: ["PRIMA", "多图推理分割", "SQuARE"]
---

# PRIMA: Multi-Image Vision-Language Models for Reasoning Segmentation

提出多图像素级推理分割任务与模型PRIMA，其SQuARE模块注入跨图像关系上下文，并发布约75万问答对的M4SEG基准，Recall与S-IoU分别提升11.8与12.2点。

[阅读原文](https://arxiv.org/abs/2412.15209)

## 内容

arXiv:2412.15209v3 Announce Type: replace-cross
Abstract: Despite significant advancements in Large Vision-Language Models (LVLMs)' capabilities, existing pixel-grounding models primarily operate in single-image settings, limiting their ability to perform detailed, fine-grained comparisons across multiple images. Conversely, current multi-image understanding models lack pixel-level grounding. We introduce the task of multi-image pixel-grounded reasoning alongside PRIMA, an LVLM that integrates reasoning segmentation with robust multi-image reasoning to produce contextually rich, pixel-grounded explanations. Central to PRIMA is SQuARE, a vision module that injects cross-image relational context into compact query-based visual tokens before fusing them with the language backbone. To support training and evaluation, we curate $M^4SEG$, a new multi-image reasoning segmentation benchmark consisting of ~750K question-answer pairs that require fine-grained visual understanding across multiple images. PRIMA outperforms state-of-the-art baselines, yielding absolute gains of 11.8 and 12.2 points in Recall and S-IoU, respectively. Ablations further demonstrate SQuARE's effectiveness in capturing cross-image relationships.
