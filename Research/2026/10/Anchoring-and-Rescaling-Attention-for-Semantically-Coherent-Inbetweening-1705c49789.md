---
title: "Anchoring and Rescaling Attention for Semantically Coherent Inbetweening"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.17651"
tags: ["生成式插帧", "关键帧锚定", "RoPE"]
---

# Anchoring and Rescaling Attention for Semantically Coherent Inbetweening

提出关键帧锚定注意力偏置与重标定时间RoPE，提升文本条件生成式插帧的一致性。

[阅读原文](https://arxiv.org/abs/2603.17651)

## 内容

arXiv:2603.17651v2 Announce Type: replace-cross
Abstract: Generative inbetweening (GI) seeks to synthesize realistic intermediate frames between the first and last keyframes beyond mere interpolation. As sequences become sparser and motions larger, previous GI models struggle with inconsistent frames with unstable pacing and semantic misalignment. Since GI involves fixed endpoints and numerous plausible paths, this task requires additional guidance gained from the keyframes and text to specify the intended path. Thus, we give semantic and temporal guidance from the keyframes and text onto each intermediate frame through Keyframe-anchored Attention Bias. We also better enforce frame consistency with Rescaled Temporal RoPE, which allows self-attention to attend to keyframes more faithfully. TGI-Bench, the first benchmark specifically designed for text-conditioned GI evaluation, enables challenge-targeted evaluation to analyze GI models. Without additional training, our method achieves state-of-the-art frame consistency, semantic fidelity, and pace stability for both short and long sequences across diverse challenges.
