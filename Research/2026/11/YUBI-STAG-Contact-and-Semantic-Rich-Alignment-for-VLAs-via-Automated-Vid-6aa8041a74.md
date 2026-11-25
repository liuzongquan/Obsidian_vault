---
title: "YUBI-STAG: Contact and Semantic-Rich Alignment for VLAs via Automated Video-Language Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09718"
tags: ["YUBI-STAG", "VLA", "视频语言对齐"]
---

# YUBI-STAG: Contact and Semantic-Rich Alignment for VLAs via Automated Video-Language Grounding

提出自动视频-语言时空标注与Grounding框架并为VLA微调，蒸馏版YUBI-VLM从原始视频少次推理恢复动作结构。

[阅读原文](https://arxiv.org/abs/2610.09718)

## 内容

arXiv:2610.09718v2 Announce Type: replace-cross
Abstract: Vision-Language-Action (VLA) models acquire broad manipulation capabilities via large-scale pretraining, yet eliciting them through language requires fine-grained alignment between instructions and physical interactions. Existing robot demonstrations typically provide only coarse task descriptions, omitting how actions are executed, including which gripper acts, which object is contacted, and how it is grasped and moved. We introduce YUBI-STAG, a framework for Spatio-Temporal Annotation and Grounding that automatically enriches manipulation demonstrations with interaction-rich semantics to align pretrained VLAs with fine-grained manipulation language. Combining contact-object segmentation with vision-language models, YUBI-STAG annotates object identities, attributes and states, per-gripper actions, bimanual coordination, and spatially grounded interactions. To address YUBI-STAG's reliance on localized sequences and multi-stage VLM inference, we distill it into YUBI-VLM. YUBI-VLM directly recovers action structure and annotations from raw, unsegmented video in few inference calls and operates from wrist views alone. We evaluate both frameworks on YUBI-STAG-Bench across temporal, semantic, and spatial grounding tasks. YUBI-VLM retains much of YUBI-STAG's annotation accuracy with fewer inference calls and shorter runtime while generalizing to unseen manipulations. Finally, post-training VLA policies on these annotations aligns them with fine-grained language and contact-aware structure. Bimanual experiments demonstrate improved performance and instruction following, including control over object identity, acting gripper, target location, and spatial relations absent from original labels.
