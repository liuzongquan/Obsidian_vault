---
title: "OccJEPA: Occlusion as Masking for Amodal Video Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29061"
tags: ["OccJEPA", "V-JEPA 2.1", "遮挡分割"]
---

# OccJEPA: Occlusion as Masking for Amodal Video Segmentation

OccJEPA将遮挡视为掩码，用预训练V-JEPA 2.1预测器补全并解码非模态掩码，比扩散方案快33.5倍且更准。

[阅读原文](https://arxiv.org/abs/2610.29061)

## 内容

arXiv:2610.29061v1 Announce Type: new
Abstract: Amodal video segmentation asks for the complete mask of an object in every frame, including the parts hidden behind other objects. The best current methods generate these masks with fine-tuned video diffusion models, which need many denoising steps and an extra depth network, and give a different answer for every sample. Self-supervised video world models of the JEPA family are trained on a closely related task: predicting the representation of masked space-time regions from the visible ones. We therefore treat occlusion as masking. The tokens that the object's visible mask does not cover are dropped, the pre-trained V-JEPA 2.1 predictor fills them in, and a light head decodes the observed and predicted features into amodal masks. The resulting model, OccJEPA (Occlusion-as-masking JEPA), is deterministic and 33.5x faster than the diffusion-based state of the art, and more accurate on SAIL-VOS, on TAO-Amodal, including a held-out test split (+4.00 AP50) and visible masks tracked by SAM2, and on Kubric. Controlled experiments trace the gain to the predictor's pre-trained weights rather than to its capacity, for world models from 87M to 1.85B parameters. Code is available at https://github.com/zgp110/occjepa.
