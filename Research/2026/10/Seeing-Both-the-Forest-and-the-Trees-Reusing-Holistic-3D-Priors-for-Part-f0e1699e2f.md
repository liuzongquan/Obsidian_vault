---
title: "Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21850"
tags: ["STRUCTPARTS", "部件分解生成", "双帧坐标"]
---

# Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation

论文提出STRUCTPARTS，通过双帧坐标交错复用整体3D先验，实现部件分解生成与编辑。

[阅读原文](https://arxiv.org/abs/2610.21850)

## 内容

arXiv:2610.21850v1 Announce Type: new
Abstract: Generating 3D assets with explicit parts requires two properties at once: geometric detail inside each part and structural coherence across the whole object. Recent image-conditioned 3D generation models adopt a structured 3D representation that anchors tokens to explicit spatial positions, capturing both properties, but their output remains a single fused mesh. We ask how a part-decomposed generation model can inherit both properties of these holistic priors, and answer with STRUCTPARTS, a framework whose core technical contribution is a dual-frame coordinate interleaving mechanism: each shape latent is interpreted under both a part-local and an object-global reference frame, and processed through a global-local inter-leaved transformer that simultaneously reuses the prior's geometric detail at the part scale and its structural coherence at the whole-object scale. As its structural input, STRUCTPARTS uses a segmented mesh scaffold, a coarse mesh paired with a face-level segmentation mask kept entirely within the prior's native 3D representation. With only lightweight finetuning, both intra-part detail and inter-part coherence emerge from the same pretrained weights. On PartObjaverse-Tiny, STRUCTPARTS matches or surpasses prior part-decomposed models at a fraction of their training cost, while naturally supporting part-mesh refinement and part-level editing.
