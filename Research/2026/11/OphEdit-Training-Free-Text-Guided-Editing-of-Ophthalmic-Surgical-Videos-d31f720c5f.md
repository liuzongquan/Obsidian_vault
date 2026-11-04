---
title: "OphEdit: Training-Free Text-Guided Editing of Ophthalmic Surgical Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07695"
tags: ["OphEdit", "手术视频编辑", "免训练"]
---

# OphEdit: Training-Free Text-Guided Editing of Ophthalmic Surgical Videos

提出首个免训练文本引导眼科手术视频编辑框架，保持解剖结构与时序一致。

[阅读原文](https://arxiv.org/abs/2605.07695)

## 内容

arXiv:2605.07695v2 Announce Type: replace
Abstract: High-fidelity surgical video generation holds great promise for medical training and AI development, yet precise, controllable editing of such videos remains a formidable challenge. Modifying surgical attributes such as instrument, tissue interactions or procedural phases is particularly difficult due to the strict anatomical and temporal constraints of ophthalmic procedures. We introduce OphEdit, the first training-free framework for text-guided editing of ophthalmic surgical videos. Our approach uses a deterministic second-order ODE inversion pipeline to capture attention Value tensors from the source video and selectively injects them into the conditional branch of classifier-free guidance during denoising, preserving the intricate anatomical geometry of the eye while mapping text-driven semantic modifications onto the video. Clinical evaluation by an ophthalmologist shows that OphEdit handles complex transformations, such as instrument swaps and procedural variations, with superior structural fidelity and temporal consistency compared to adapted general-domain video editors, offering a scalable route to diverse surgical training data. The code and prompts can be accessed at https://github.com/ophedit/OphEdit
