---
title: "LaP-Forensics: Latent-Pixel Consistency Guided Multimodal Reasoning for Deepfake Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.25962"
tags: ["LaP-Forensics", "隐空间残差", "深度伪造检测"]
---

# LaP-Forensics: Latent-Pixel Consistency Guided Multimodal Reasoning for Deepfake Detection

提出LaP-Forensics，用DDIM反演重建残差图增强RGB语义并做GRPO优化，在UniversalFakeDetect上实现跨生成器检测。

[阅读原文](https://arxiv.org/abs/2607.25962)

## 内容

arXiv:2607.25962v2 Announce Type: replace
Abstract: Recent generative models can produce images with few obvious visual artifacts, weakening detectors and explanations that rely only on surface appearance. We present LaP-Forensics, a multimodal framework that augments RGB semantics with reconstruction-based forensic evidence. A frozen Stable Diffusion DDIM inversion-reconstruction model provides a fixed reconstruction reference, and its residual map measures local compatibility with that reference. Independent projectors encode the RGB image and residual map before a structured Where-What-Why model predicts a textual analysis and an artifact mask. Supervised fine-tuning is followed by Group Relative Policy Optimization (GRPO), whose reward combines mask overlap with output-structure and evidence-reference terms. These text-side terms encourage the model to refer to the consistency map but do not constitute a verifier of free-form textual truth. A separate image-level head fuses RGB and DDIM-residual class features. Experiments show cross-generator detection on UniversalFakeDetect and competitive artifact localization on the official SynthScars benchmark. Controlled cue-construction, inversion-horizon, component, reward-term, and counterfactual analyses support the utility of the residual stream under the evaluated settings, while free-form textual faithfulness and reliability under post-processing remain open limitations.
