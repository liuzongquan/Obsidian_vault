---
title: "Model Guides You How to Draw: Adaptive Visual Gating for Unified Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.10004"
tags: ["AdaViG", "多模态推理", "视觉门控"]
---

# Model Guides You How to Draw: Adaptive Visual Gating for Unified Multimodal Reasoning

提出免训练自适应视觉门控AdaViG，根据生成意图和视觉保真度提前中止无用视觉步骤，准确率最高提升5.7%。

[阅读原文](https://arxiv.org/abs/2607.10004)

## 内容

arXiv:2607.10004v2 Announce Type: replace
Abstract: In interleaved reasoning, unified multimodal models (UMMs) generate both textual and visual steps as part of their intermediate reasoning traces. This capability has demonstrated great potential for multimodal mathematical reasoning. However, generating intermediate visual steps is not always helpful, as frequently triggering visual generation incurs substantial computational and memory overhead. Furthermore, our investigation shows that indiscriminate visual generation can even be harmful, as imperfect visual steps often introduce erroneous evidence that derails subsequent reasoning. In this work, we observe that the model's internal signals can indicate whether a visual step will benefit reasoning before visual generation completes. Specifically, we identify two key signals: (i) Generation Intent, which reflects whether the model has a concrete textual plan for what to draw, and (ii) Visual Fidelity, which measures whether the generation remains grounded in the original input image. Leveraging these signals, we propose AdaViG, a training-free adaptive visual gating method for unified multimodal reasoning. AdaViG dynamically evaluates each triggered visual step at an early generation stage and aborts it when both signals are weak, thereby preventing misleading visual evidence from entering the reasoning trace while avoiding unnecessary computation. Comprehensive experiments show that AdaViG improves accuracy by up to 5.7% while reducing visual generation FLOPs by 25.0%-91.0% and wall-clock latency by 15.4%-45.6%. Our code is available at https://github.com/wxgao8/AdaViG.
