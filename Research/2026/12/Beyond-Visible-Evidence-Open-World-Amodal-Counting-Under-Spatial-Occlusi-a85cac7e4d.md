---
title: "Beyond Visible Evidence: Open-World Amodal Counting Under Spatial Occlusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.12702"
tags: ["CountOCC", "遮挡计数", "开放世界"]
---

# Beyond Visible Evidence: Open-World Amodal Counting Under Spatial Occlusion

提出开放世界非模态计数框架CountOCC，多数据集MAE较CountGD降低20%至66%。

[阅读原文](https://arxiv.org/abs/2511.12702)

## 内容

arXiv:2511.12702v3 Announce Type: replace
Abstract: Object counting has achieved remarkable success on visible instances, yet existing open-world counting methods remain vulnerable under spatial occlusion. This limitation arises because backbone networks encode only visible surfaces and therefore lack the missing target evidence needed for amodal enumeration. To address this, we present CountOCC, an open-world amodal counting framework that reconstructs occlusion-aware features through hierarchical multimodal guidance. CountOCC integrates spatial context from visible regions with semantic guidance from text and visual embeddings to reconstruct features at occluded locations across multiple pyramid levels. We further enforce attention consistency between occluded and unoccluded views, encouraging spatially aligned target-conditioned attention maps. Together, these mechanisms preserve counting-relevant evidence needed for accurate amodal counting. For evaluation, we construct FSC-147-OCC and CARPK-OCC and further evaluate on CAPTURe-Real and KINS datasets. Compared with CountGD, CountOCC reduces MAE by 26.66%/20.32% on FSC-147-OCC validation/test, 47.52% on CARPK-OCC, 28.52% on CAPTURe-Real, and 66.23% on KINS, demonstrating robust open-world amodal counting under spatial occlusion. Code: https://github.com/Safaeid48/CountOCC
