---
title: "DecFlowEdit: Self-Localized Flow-based Image Editing via Guidance Decoupling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34237"
tags: ["DecFlowEdit", "引导解耦", "图像编辑"]
---

# DecFlowEdit: Self-Localized Flow-based Image Editing via Guidance Decoupling

解耦流式图像编辑中定位与编辑的最优引导尺度，背景结构距离较FlowEdit降低约61-73%。

[阅读原文](https://arxiv.org/abs/2609.34237)

## 内容

arXiv:2609.34237v2 Announce Type: replace
Abstract: Flow-based image editing (FlowEdit) enables inversion-free semantic changes through the difference between source and target velocities. In this paper, we observe that FlowEdit's default classifier-free guidance (CFG) configuration, with asymmetric source and target scales, causes substantial background leakage. Matching these guidance scales, for example by removing CFG, improves edit-relevant localization but severely degrades editability. To get the best of both worlds, we propose DecFlowEdit, which decouples the optimal guidance scales for localization and for editing in flow-based generative models. In particular, DecFlowEdit first extracts an edit-relevant prior by temporally aggregating velocity differences evaluated without CFG, and then uses this prior to reweight the original updates under default CFG. Our method remains training-free and inversion-free, requiring neither external spatial masks nor attention manipulation. Experiments on PIE-Bench across FLUX.1-dev, SD3, and SD3.5 show that DecFlowEdit improves background preservation, reducing structure distance by approximately 61-73% and background LPIPS by 68-80% relative to FlowEdit at comparable editing fidelity.
