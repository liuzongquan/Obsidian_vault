---
title: "Scale-Aware Reference Attention for Mannequin-to-Model Gown Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28101"
tags: ["SARA", "尺度感知注意力", "服装生成"]
---

# Scale-Aware Reference Attention for Mannequin-to-Model Gown Generation

提出尺度感知参考注意力并构建Kiss3000，提升礼服生成的局部细节保真度。

[阅读原文](https://arxiv.org/abs/2611.28101)

## 内容

arXiv:2611.28101v1 Announce Type: new
Abstract: Formal gowns are sold online with photos of models wearing them, and buyers zoom in to inspect sequins, lace and beading. Image editors can turn a photo of a gown on a mannequin into a convincing photo of a person wearing it, but they receive every reference photo without any notion of its magnification, and the fine detail of the gown is lost when the output is viewed up close. We propose scale-aware reference attention (SARA), which tells an open diffusion transformer the zoom level of the output and of every reference photo, biases the attention of the output toward references of a similar zoom level, uses macro photos of the fabric as references, and is trained on a mix of whole-garment and zoomed targets. To train and evaluate it, we introduce Kiss3000, a dataset of 915 high-resolution mannequin photos and 2274 on-model photos of formal gowns with cross-domain pairs and splits by style, and zoom-crop evaluation, which compares garment crops at full, half and local scale without pixel alignment and judges local fidelity with two vision-language models gated on control crops. With this protocol, Nano Banana Pro at 4K, the highest-resolution commercial editor we test, loses or redraws local detail on 14 of 20 test gowns. At 1536x2048 pixels, both judges prefer SARA over a LoRA fine-tuning baseline on 18 test items and the baseline on 6 (p=0.023), and over the base model on 26 against 4 (p=5.9e-5), while SARA keeps the gown design as often as the baseline.
