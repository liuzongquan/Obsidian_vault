---
title: "CORAL: Correspondence Alignment for Improved Virtual Try-On"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.17636"
tags: ["CORAL", "虚拟试衣", "对应对齐"]
---

# CORAL: Correspondence Alignment for Improved Virtual Try-On

提出CORAL显式对齐人物-服装注意力与外部对应，改善虚拟试衣细节。

[阅读原文](https://arxiv.org/abs/2602.17636)

## 内容

arXiv:2602.17636v2 Announce Type: replace
Abstract: Existing methods for Virtual Try-On (VTON) often struggle to accurately transfer garment appearance, especially in unpaired settings where accurate person-garment correspondence is required. These methods do not explicitly supervise person-garment alignment, leaving correspondence to be learned implicitly within the generation model. In this paper, we first analyze full self-attention in DiT-based architectures and show that person-to-garment query-key matching aligned with local geometric correspondence is closely related to try-on quality. Building on this insight, we introduce CORrespondence ALignment (CORAL), a DiT-based framework that explicitly aligns query-key matching with robust external correspondences. CORAL integrates two complementary components: a correspondence distillation loss that aligns reliable matches with person-to-garment attention, and an entropy minimization loss that sharpens the attention distribution. For evaluation, we further propose a VLM-based evaluation protocol to better reflect human preference. CORAL consistently improves over the baseline, enhancing both global shape transfer and local detail preservation. Extensive ablations validate our design choices.
