---
title: "Generalizable AI-Generated Image Detection with Embedding-Space Explanations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04111"
tags: ["FOX", "AI图像检测", "可解释"]
---

# Generalizable AI-Generated Image Detection with Embedding-Space Explanations

提出FOX先锁定DINOv3检测器再用其表征引导轻量VLM做取证解释，14个未见生成器上平均AUC 97.4。

[阅读原文](https://arxiv.org/abs/2611.04111)

## 内容

arXiv:2611.04111v1 Announce Type: cross
Abstract: AI-generated images have reached unprecedented realism, while instruction-driven AI editors re-synthesize images for local changes, leaving no splice boundary to localize. Most detectors are black boxes with unverifiable verdicts and generalize poorly because adapting a backbone on the detection distribution memorizes generator-specific fingerprints that quickly become obsolete. Specialist detectors built on pure-vision representations, particularly DINOv3, generalize well across generators, but explainable methods forgo this advantage: jointly training one multimodal model for classification and language generation subjects its visual representation to the language objective. We therefore require that explanation training cannot alter the verdict. We introduce FOX, which first builds and locks a specialist DINOv3 detector, then uses its representation to guide a lightweight VLM toward forensic explanation. A joint-embedding predictor maps locked visual evidence into a frozen text encoder's semantic space, producing guidance that the VLM verbalizes on demand. FOX achieves 97.4 mean AUC across 14 unseen generators, 69.8 BERTScore on XPlainVerse, and 56.1 on LOKI.
