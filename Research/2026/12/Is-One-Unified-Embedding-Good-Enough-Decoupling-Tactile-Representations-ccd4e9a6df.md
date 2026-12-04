---
title: "Is One Unified Embedding Good Enough? Decoupling Tactile Representations via Physics-Oriented Expert Post-Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04871"
tags: ["触觉专家", "低秩解耦", "TALDE"]
---

# Is One Unified Embedding Good Enough? Decoupling Tactile Representations via Physics-Oriented Expert Post-Training

TALDE以后训练方式构建物理导向低秩专家，粗糙度识别平均提升7.5%、滑移检测提升13.3%。

[阅读原文](https://arxiv.org/abs/2612.04871)

## 内容

arXiv:2612.04871v1 Announce Type: new
Abstract: Understanding physical interactions involves inferring object properties and contact states from tactile cues that reflect local deformation and force variations. Optical tactile sensors capture these cues as visual patterns that encode intertwined physical factors. Current methods typically learn a unified embedding to support diverse tactile data and tasks from such observations, while static and dynamic tasks rely on different aspects of contact information. In this paper, we propose \textbf{TA}ctile \textbf{L}ow-rank \textbf{D}ecoupled \textbf{E}xperts (TALDE), a self-supervised post-training framework that promotes tactile property specialization through decoupled low-rank experts built upon pretrained tactile encoders. Guided by physics-oriented proxy objectives, experts are encouraged to specialize in geometric structure, mechanical response, and temporal dynamics without physical annotations or downstream task supervision. Experts complement the original unified embedding with physics-oriented features, enhancing its versatility across both static and dynamic tactile tasks. TALDE achieves consistent improvements across diverse tactile encoders and benchmarks, averaging 7.5\% in roughness recognition and 13.3\% in slip detection compared to pretrained baselines. Further analyses reveal complementary representation utility, and distinct expert responses associated with the physical properties.
