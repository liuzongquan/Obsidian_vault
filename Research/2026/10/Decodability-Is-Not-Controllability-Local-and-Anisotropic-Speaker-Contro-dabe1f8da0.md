---
title: "Decodability Is Not Controllability: Local and Anisotropic Speaker Control in Continuous-Latent TTS"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29345"
tags: ["VoxCPM2", "TTS说话人控制", "可解码性"]
---

# Decodability Is Not Controllability: Local and Anisotropic Speaker Control in Continuous-Latent TTS

在VoxCPM2中发现说话人线性可解码性不等于可控性，早期参考音频位置的编辑才能实现目标说话人主导。

[阅读原文](https://arxiv.org/abs/2610.29345)

## 内容

arXiv:2610.29345v1 Announce Type: cross
Abstract: High linear decodability does not entail causal controllability in continuous-latent text-to-speech (TTS). In VoxCPM2, position-matched probes and equal-norm interventions across 30 speakers and 60 directed dyads expose this separation: reference-audio states at the final residual acoustic language model layer (RALM L7) retain 0.970 probe accuracy, yet aligned edits yield 0/60 target-dominant dyads. Edits at early reference-audio positions produce the opposite pattern. At L0, pair-aligned updates increase target similarity by 0.326 and achieve target dominance in all 60 dyads, against at most 1/60 under any equal-norm direction or position control. Independent speaker encoders, retrieval against held-out speaker prototypes, and double-blind listening confirm that the shifted voice is heard as the intended target. Cross-architecture interventions in dots.tts distinguish backbone leverage from direct acoustic control: backbone edits displace the source without target attraction, while x-vector ablation reduces source similarity from 0.849 to 0.006. These findings identify two requirements for training-free speaker control: geometric specificity and a computational route that carries the intended speaker condition into acoustic synthesis.
