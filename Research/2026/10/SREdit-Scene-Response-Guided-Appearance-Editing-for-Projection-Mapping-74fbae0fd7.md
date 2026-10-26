---
title: "SREdit: Scene Response Guided Appearance Editing for Projection Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32792"
tags: ["SREdit", "投影映射", "外观编辑"]
---

# SREdit: Scene Response Guided Appearance Editing for Projection Mapping

SREdit用场景响应图引导预训练图像编辑器，改善投影映射外观编辑的几何对齐与可投影再现性。

[阅读原文](https://arxiv.org/abs/2610.32792)

## 内容

arXiv:2610.32792v1 Announce Type: new
Abstract: Projection-based appearance editing changes selected visual attributes of a physical object through projection mapping (PM). To display a desired appearance, PM typically uses projector compensation, which computes a projector input that counteracts the geometric and photometric distortions of the scene. Compensation can only approximate this appearance within the available projection range, and it cannot revise the appearance itself. Pretrained LLM-based image editors provide a direct way to produce the desired appearance from a text prompt or reference image; projector compensation can then attempt to reproduce the edited result through projection. However, these editors do not have an accurate measure of the scene geometry or scene response. Therefore, their outputs may contain geometric misalignment, inconsistent shading, or changes outside the available projection range, which downstream projector compensation cannot correct. To address this problem, we introduce SREdit, an efficient response-guided framework for projection-based appearance editing. SREdit estimates a scene response map from the reconstructed scene that reflects how strongly projected illumination can affect different surface regions. SREdit uses the source appearance to constrain the early sampling process and preserve registration with the fixed physical object, while the scene response map adapts the amount of editing across surface regions. Experiments across two pretrained image editors show that SREdit improves projected appearance quality and reproduction fidelity. It adds less than one second per image with negligible VRAM overhead. Participants also consistently preferred the results produced with SREdit in our user study.
