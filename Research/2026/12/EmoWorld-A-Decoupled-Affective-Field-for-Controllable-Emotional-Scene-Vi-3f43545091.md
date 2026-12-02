---
title: "EmoWorld: A Decoupled Affective Field for Controllable Emotional Scene Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06231"
tags: ["EmoWorld", "情感视频生成", "氛围引导"]
---

# EmoWorld: A Decoupled Affective Field for Controllable Emotional Scene Video Generation

从3244对中性-情感全景图提取氛围方向与语义线索，在冻结视频扩散模型上做三步情感引导，无需情感视频配对或微调。

[阅读原文](https://arxiv.org/abs/2608.06231)

## 内容

arXiv:2608.06231v2 Announce Type: replace
Abstract: Controlling how a scene feels requires coordinating visual atmosphere, meaningful objects, and their evolution over time. EmoWorld derives these controls from paired two-dimensional images and applies them in a frozen video diffusion transformer, without paired emotional videos or generator fine-tuning. We construct 3,244 neutral-emotional panorama pairs across 27 emotion categories. The same pairs provide atmosphere directions through visual feature differences and reusable scene cues through language descriptions. Atmosphere Affective Steering (AAS) applies the directions to hidden states; Semantic Affective Steering (SAS) projects cue-induced velocity changes away from the measured AAS response to reduce interference between the controls. Temporal Affective Steering (TAS) uses separate schedules to interpolate atmosphere and cue residuals over video frames. In matched text-to-video comparisons, EmoWorld improves CLIP-Emo by approximately 12% over cue prompting and the affect-margin change by over 70% relative to velocity interpolation. In a target-blind study with 48 participants, scores derived from their descriptions favor EmoWorld over velocity interpolation in eight of nine matched groups. EmoWorld supports T2V and I2V generation, camera-conditioned atmosphere control, and temporal emotion transitions for cinematic previsualization and interactive scene authoring.
