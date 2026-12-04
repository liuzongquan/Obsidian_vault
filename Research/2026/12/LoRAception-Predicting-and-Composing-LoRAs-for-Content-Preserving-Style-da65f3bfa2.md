---
title: "LoRAception: Predicting and Composing LoRAs for Content-Preserving Style Transfer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04654"
tags: ["LoRAception", "风格迁移", "超网络"]
---

# LoRAception: Predicting and Composing LoRAs for Content-Preserving Style Transfer

LoRAception扩展风格LoRA超网络预测内容与风格适配并在权重空间组合，实现无需逐参考优化的内容保持风格迁移。

[阅读原文](https://arxiv.org/abs/2612.04654)

## 内容

arXiv:2612.04654v1 Announce Type: new
Abstract: Content-preserving style transfer aims to transfer the appearance of a reference image while retaining the subject and spatial structure of a content image. Recent image-to-LoRA hypernetworks enable feed-forward style adaptation, but their predictions primarily capture appearance rather than image-specific content. We introduce LoRAception, a framework that extends a pretrained style-LoRA hypernetwork to predict both content and style adaptations, enabling their composition directly in weight space. Using lightweight, switchable adapters, we learn to predict content LoRAs through self-reconstruction while preserving the original style predictor. We then adapt the content pathway to complement native image-reference conditioning by reconstructing original images from layout-preserving stylizations. To combine the predicted adaptations, we propose a residual composition rule that removes a dominant reference-independent component of style predictions, mitigating interference between content preservation and stylization. The resulting LoRA supports controllable style transfer without per-reference optimization, with independently predicted adaptations that can be cached and recombined across content-style pairs. Experiments demonstrate that content LoRAs encode image-specific spatial information beyond text prompts and substantially improve content preservation over style-only predictions. Under matched reference conditioning, residual composition also achieves stronger style alignment than the original style predictor. LoRAception thus enables feed-forward prediction and flexible composition of content and style adaptations from arbitrary reference images.
