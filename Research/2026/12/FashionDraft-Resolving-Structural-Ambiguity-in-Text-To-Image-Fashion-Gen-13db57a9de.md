---
title: "FashionDraft: Resolving Structural Ambiguity in Text-To-Image Fashion Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05373"
tags: ["FashionDraft", "服装生成", "草图中间表示"]
---

# FashionDraft: Resolving Structural Ambiguity in Text-To-Image Fashion Generation

提出FashionDraft两阶段生成框架，以灰度服装草图作为文本到照片级图像的中间表示，改善结构保真度。

[阅读原文](https://arxiv.org/abs/2612.05373)

## 内容

arXiv:2612.05373v1 Announce Type: cross
Abstract: Text prompts effectively specify semantic garment attributes such as category, fabric and style, yet remain inherently ambiguous with respect to spatial structure, silhouette and human pose which are key factors for photo realistic fashion image synthesis. In professional fashion design, such ambiguities are resolved through hand drawn sketches that explicitly encode structural intent prior to visual refinement. In contrast, existing text to image models fail to produce reliable sketch representations, often yielding colored illustrations, distorted anatomy or inconsistent silhouettes which limits their applicability in design workflows. We propose FashionDraft, a fully generative two stage framework that reinstates sketching as an explicit intermediate representation between text and photorealistic imagery. Given a textual description, FashionDraft first generates a structure consistent grayscale fashion sketch and subsequently synthesizes a photo realistic garment image conditioned jointly on the text and the generated sketch. To this end, we introduce a diffusion based sketch generator finetuned on a sketch specific dataset FDSketch and trained with structure aware losses that enforce anatomical coherence and garment contour consistency. The generated sketches provide a strong structural prior that resolves text induced ambiguities and effectively guides downstream image synthesis. Extensive experiments demonstrate that FashionDraft significantly improves structural fidelity, anatomical correctness and visual realism compared to direct text to image baselines.
