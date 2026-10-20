---
title: "Harnessing Textual Refusal Directions for Multimodal Safety"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.31876"
tags: ["MARS", "多模态安全", "拒答方向"]
---

# Harnessing Textual Refusal Directions for Multimodal Safety

发现文本拒答方向可跨模态泛化，提出免训练方法MARS，通过激活中心化与信任域缩放注入多模态安全且保持通用能力。

[阅读原文](https://arxiv.org/abs/2606.31876)

## 内容

arXiv:2606.31876v3 Announce Type: replace
Abstract: Safety in Multimodal Large Language Models (MLLMs) depends on unsafe multimodal data for post-training alignment or activation steering. However, such data is hard to collect, must be gathered anew for each modality, and its collection and distribution raise ethical and legal concerns. In this work, we relax this constraint and investigate whether textual refusal directions, extracted directly from the LLM backbone, generalize across modalities (i.e., image, video). Preliminary findings confirm this ability, though effectiveness is conditioned by layer selection, steering strength, and cross-modal alignment, with the latter causing safe multimodal inputs to be spuriously steered toward refusal. Building on this, we introduce Modality-Agnostic Refusal Steering (MARS), a lightweight training-free approach that injects multimodal safety without the need for multimodal safety data. MARS corrects modality misalignment via activation centering, adaptively scales steering strength within a geometrically defined trust region, and selects the optimal intervention layer, operating at the first generated token. Evaluated on five SOTA MLLMs across safety, utility, and video jailbreak, MARS achieves consistent safety gains while preserving utility up to over-refusal. MARS reveals that safety-relevant structure is shared across modalities and that textual refusal directions are a powerful and underexplored foundation for multimodal alignment.
