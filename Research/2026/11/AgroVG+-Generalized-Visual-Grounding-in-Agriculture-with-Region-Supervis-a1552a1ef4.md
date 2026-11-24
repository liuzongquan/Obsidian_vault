---
title: "AgroVG+: Generalized Visual Grounding in Agriculture with Region-Supervised Action Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29396"
tags: ["AgroVG+", "农业视觉定位", "ReSAG"]
---

# AgroVG+: Generalized Visual Grounding in Agriculture with Region-Supervised Action Generation

发布由农学专家标注的农业广义视觉定位数据集AgroVG+（7,404图），并提出区域监督动作生成框架ReSAG。

[阅读原文](https://arxiv.org/abs/2611.29396)

## 内容

arXiv:2611.29396v1 Announce Type: new
Abstract: Generalized visual grounding in agriculture requires localizing all objects that match a natural-language description and recognizing when no matching target is present. We introduce AgroVG+, a dataset whose referring expressions are all written and reviewed by agricultural experts based on image content and corresponding target sets. The dataset comprises 7,404 images and 10,081 query records across six agricultural scene families, covering single-target, multi-target, and target-absent cases. We also propose ReSAG (Region-Supervised Action Generation), a framework that couples regional evidence supervision with explicit box-generation and termination decisions. ReSAG assigns each target an equally weighted supervision term on a shared spatial evidence distribution computed before answer generation. The BOX/END protocol exposes a choice between generating another box and terminating the response at box boundaries, while coordinates are generated using the original language vocabulary. Regional and sequence objectives jointly train a shared language decoder. On AgroVG+, ReSAG outperforms coordinate-only fine-tuning on single- and multi-target exact-set accuracy, and achieves higher aggregate accuracy than either component alone in ablations.
