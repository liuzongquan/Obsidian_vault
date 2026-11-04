---
title: "Annotations Mitigate Post-Training Mode Collapse"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09995"
tags: ["标注锚定", "模式崩塌", "后训练"]
---

# Annotations Mitigate Post-Training Mode Collapse

提出标注锚定训练，将预训练语义多样性保留到后训练，多样性崩塌减少至多6倍。

[阅读原文](https://arxiv.org/abs/2605.09995)

## 内容

arXiv:2605.09995v2 Announce Type: replace
Abstract: Post-training (via supervised fine-tuning) improves instruction-following, but often induces semantic mode collapse by biasing models toward low-entropy fine-tuning data at the expense of the high-entropy pretraining distribution. Crucially, we find this trade-off worsens with scale. To close this semantic diversity gap, we propose annotation-anchored training, a principled method that enables models to adopt the preference-following behaviors of post-training without sacrificing the inherent diversity of pretraining. Our approach is simple: we pretrain on documents paired with semantic annotations, inducing a rich annotation distribution that reflects the full breadth of pretraining data, and we preserve this distribution during post-training. This lets us sample diverse annotations at inference time and use them as anchors to guide generation, effectively transferring pretraining's semantic richness into post-trained models. We find that models trained with annotation-anchored training can attain $6 \times$ less diversity collapse than models trained with SFT, and improve with scale.
