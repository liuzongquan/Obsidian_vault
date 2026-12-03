---
title: "Time-Reversal On-Policy Distillation for Video LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01875"
tags: ["TRoD", "视频LLM", "时间方向"]
---

# Time-Reversal On-Policy Distillation for Video LLMs

论文提出时间反转在线蒸馏TRoD，无需方向标签即提升视频LLM对时间方向性的辨识能力。

[阅读原文](https://arxiv.org/abs/2612.01875)

## 内容

arXiv:2612.01875v2 Announce Type: replace-cross
Abstract: Video language models (Video-LLMs) are becoming increasingly important for understanding and reasoning about visual information, supporting applications such as video question answering, video captioning, and event recognition. While they have become increasingly capable of recognizing objects, scenes, and individual actions in videos, understanding how these events unfold over time remains challenging. In particular, they often struggle to distinguish a video from the same video played backwards, revealing a weakness in their ability to capture temporal directionality. We observe that Video-LLMs encode temporal direction information in their intermediate hidden representations, yet fail to reliably express it in their predictions. To address this, we employ temporal reversal as a source of counterfactual supervision: by considering a video alongside its exact reversal, we encourage the model to distinguish predictions associated with the correct temporal ordering from those associated with the opposite ordering. We propose time-reversal on-policy distillation (TRoD), which trains a student to selectively amplify the direction-sensitive component of a frozen teacher's predictions while retaining their shared, direction-invariant information, without requiring directional labels, external rewards, or architectural changes. We provide theoretical analysis to explain how TRoD improves temporal directionality and demonstrate its effectiveness across multiple Video-LLMs, improving the average score across eight temporal benchmark measures.
