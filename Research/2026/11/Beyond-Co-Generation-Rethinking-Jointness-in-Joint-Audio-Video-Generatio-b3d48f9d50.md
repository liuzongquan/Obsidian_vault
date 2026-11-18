---
title: "Beyond Co-Generation: Rethinking Jointness in Joint Audio-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22857"
tags: ["JointREPA", "音视频生成", "UNSAIDBench"]
---

# Beyond Co-Generation: Rethinking Jointness in Joint Audio-Video Generation

论文提出内在联合性指标与JointREPA，并构建UNSAIDBench评估音视频生成的语义一致性。

[阅读原文](https://arxiv.org/abs/2611.22857)

## 内容

arXiv:2611.22857v1 Announce Type: new
Abstract: Our aim is to advance the understanding of genuine audio-visual coordination in joint text-to-audio-video (T2AV) generation, with particular emphasis on semantic consistency. Evaluating audio-visual consistency in T2AV generation is nontrivial, as detailed text prompts obscure whether such consistency stems from genuine cross-modal coordination or merely from independent text following. To isolate the former, we introduce intrinsic jointness: the ability of audio and video to produce the same realization for details left underspecified by the prompt. Using semantically underspecified prompts (e.g., "musical instrument playing" rather than "electric guitar playing"), we investigate four recent models and reveal their limited intrinsic jointness. To address this limitation, we propose JointREPA, a simple representation alignment-based post-training method to facilitate cross-modal coordination. Since existing benchmarks use semantically detailed prompts, we introduce UNSAIDBench, a benchmark designed to evaluate intrinsic jointness under semantic underspecification. Experiments across two distinct models and three benchmarks, including UNSAIDBench, demonstrate that JointREPA consistently improves semantic consistency.
