---
title: "PTQ4SAM3: Semantics-Preserving Post-Training Quantization for Segment Anything Model 3"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06143"
tags: ["PTQ4SAM3", "SAM 3量化", "提示对齐漂移"]
---

# PTQ4SAM3: Semantics-Preserving Post-Training Quantization for Segment Anything Model 3

针对SAM 3提出语义保持后训练量化SPQ，W4A8下RefCOCO Pr@0.5从42.1提升到72.5。

[阅读原文](https://arxiv.org/abs/2611.06143)

## 内容

arXiv:2611.06143v1 Announce Type: new
Abstract: Segment Anything Model 3 (SAM 3) can segment objects from text prompts and track them across video, but its memory and computation costs make deployment difficult. Post-training quantization (PTQ) reduces these costs by using fewer bits. However, a quantized model can select the wrong object or lose track of its target across frames. We call this prompt-alignment drift. Controlled tests show that perturbing low-variance feature directions strongly affects target selection. We propose Semantics-Preserving Quantization (SPQ), which gives more calibration weight to concept-sensitive parameters, preserves residual features, and corrects the mean error in video memory. Fixed text concepts guide calibration without task annotations. All three components operate offline and add no inference operators. With a W4A8 image encoder, SPQ improves RefCOCO Pr@0.5 from 42.1 to 72.5 over PTQ4SAM while retaining 54.8 COCO mask AP. Experiments on LVIS, RefCOCO variants, and SA-V show consistent gains. A CLIP study also shows improved image-text retrieval.
