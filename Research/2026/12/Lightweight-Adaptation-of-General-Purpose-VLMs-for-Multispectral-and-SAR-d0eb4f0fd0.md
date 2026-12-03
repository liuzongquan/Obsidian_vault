---
title: "Lightweight Adaptation of General-Purpose VLMs for Multispectral and SAR Image Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02187"
tags: ["MVSA", "多光谱", "SAR"]
---

# Lightweight Adaptation of General-Purpose VLMs for Multispectral and SAR Image Understanding

提出Multiview Sensor Adaptation轻量框架，将多光谱/SAR观测渲染为六视图并联合LoRA适配与EC-DPO，在BigEarthNet-v2上Qwen3-VL微F1从0.5921升至0.8526。

[阅读原文](https://arxiv.org/abs/2609.02187)

## 内容

arXiv:2609.02187v2 Announce Type: replace
Abstract: Adapting general-purpose vision-language models (VLMs) to multispectral imagery (MSI) and synthetic aperture radar (SAR) requires more than compatible inputs: rendered sensor patterns differ from natural images, and predicted classes can contradict stated evidence. We propose Multiview Sensor Adaptation (MVSA), a lightweight framework that retains the pretrained architecture and its native multi-image interface. MVSA renders aligned observations into six three-channel views, with physical names identifying their spectral or radar content in the prompt. Joint visual and language low-rank adaptation (LoRA) trains the model to predict classes and supporting evidence from these views. To target class omissions despite supporting evidence, evidence-consistency direct preference optimization (EC-DPO) contrasts complete responses with alternatives that omit one true class while retaining identical evidence. On BigEarthNet-v2, adaptation improves Qwen3-VL micro F1 from 0.5921 to 0.8526 under the same six-view interface; EC-DPO increases exact match from 0.4288 to 0.4720 over joint supervised fine-tuning. Controlled experiments show that shared bands can mask reliance on derived views, while sensor interventions reveal greater SAR reliance under clouds. Experiments across six VLM backbones, flood verification, and dense captioning evaluate the interface's broader applicability.
