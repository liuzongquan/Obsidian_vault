---
title: "LoRAccord: Label-Free Model Merging of LoRA Adapters for Vision-Language Models Trained on Data That Cannot Be Shared"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35640"
tags: ["LoRAccord", "模型合并", "LoRA"]
---

# LoRAccord: Label-Free Model Merging of LoRA Adapters for Vision-Language Models Trained on Data That Cannot Be Shared

提出LoRAccord，无标签选择合并尺度，合并LoRA适配器，在CLIP与医疗VLM上平均领先。

[阅读原文](https://arxiv.org/abs/2611.35640)

## 内容

arXiv:2611.35640v1 Announce Type: cross
Abstract: Sharing model weights is much easier than sharing data. Hospitals and other data holders fine-tune LoRA adapters of one open vision or vision-language model on data that cannot leave them, and want one adapter that does what all of theirs do, built without moving data or labels and served without a router. RegMean merges such adapters in closed form from statistics of each layer's inputs, but fixes the scale of the merged update at 1/K for K adapters. The best scale moves from merge to merge: below 1/K on CLIP, above it on the medical models. LoRAccord is a training-free, label-free model merging method. It solves the regression once from base-model statistics, picks the scale of each merge by its agreement with each adapter on unlabeled inputs, and returns one exact LoRA. On all seven pools of our ablation, this label-free pick is the scale that labeled validation data would select. On two CLIP backbones, three medical VLMs and Gemma-4-31B, LoRAccord has a higher average than every baseline we compare, up to 8.8 points above RegMean. It also leads on four language-model pools, and merges ten dermoscopy sites into one adapter 8.0 points above the best site.
