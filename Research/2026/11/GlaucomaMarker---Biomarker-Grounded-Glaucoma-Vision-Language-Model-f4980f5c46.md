---
title: "GlaucomaMarker - Biomarker-Grounded Glaucoma Vision-Language Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28332"
tags: ["GlaucomaMarker", "生物标志物", "视网膜VLM"]
---

# GlaucomaMarker - Biomarker-Grounded Glaucoma Vision-Language Model

将分割掩码转为11种生物标志物文本训练视网膜VLM，临床队列AUROC 0.905。

[阅读原文](https://arxiv.org/abs/2611.28332)

## 内容

arXiv:2611.28332v1 Announce Type: new
Abstract: Glaucoma is a leading cause of irreversible blindness. In the current clinical setting, glaucoma diagnosis is generally conducted by assessing optic disc cupping and asymmetry. Vision-language models (VLMs) have been utilized in recent years for glaucoma, mostly trained on fixed templates or AI-generated captions, as no public text describes the biomarkers. Our proposed framework, GlaucomaMarker, hypothesizes that retinal structural biomarkers can ground glaucoma-based VLMs. It converts public segmentation masks into sentences describing eleven biomarkers, to teach retinal foundation models to read them. We applied this framework to RETFound (GlaucomaMarker-R) and FLAIR (GlaucomaMarker-F), training on 9,778 images that yielded 45,190 image-text pairs. On a real-world clinical cohort, GlaucomaMarker-F detects glaucoma with an AUROC of 0.905, against 0.848 for FLAIR, and both read the biomarkers where baselines stay near random guessing. Since the biomarker text is computed from existing masks, it comes at no extra cost.
