---
title: "CaptionFuse: Training-Free Composed Product Retrieval Via VLM Intent Captioning and Weighted Embedding Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26661"
tags: ["CaptionFuse", "组合图像检索", "VLM意图描述"]
---

# CaptionFuse: Training-Free Composed Product Retrieval Via VLM Intent Captioning and Weighted Embedding Fusion

论文提出免训练组合商品检索方法CaptionFuse，用VLM生成补全属性的商品标题并加权融合嵌入，R@10较原始文本修改提升6.5点。

[阅读原文](https://arxiv.org/abs/2610.26661)

## 内容

arXiv:2610.26661v1 Announce Type: new
Abstract: Composed Image Retrieval (CIR) retrieves products matching a reference image modified by natural language---a core capability for eCommerce search. Existing training-free methods fuse CLIP embeddings via arithmetic, but we identify a fundamental limitation: user text modifications are attribute-sparse---a user who types ``make it red with shorter sleeves'' specifies what to change but not what to keep (the floral pattern, the V-neck, the fit-and-flare silhouette). We introduce language-space fusion: a Vision-Language Model (VLM) jointly interprets the reference image and modification to generate a visually grounded product-title caption---e.g., ``Red floral fit-and-flare dress with short sleeves and V-neck''---that fills in the missing attributes from the image. Our method, CaptionFuse, requires no task-specific training and is model-agnostic. A controlled experiment confirms that attribute content--- not linguistic style---drives the gains: imperative and descriptive captions with identical attributes achieve equal R@10, while both outperform raw modifications by +6.5 points.
