---
title: "Beyond Perfect Noise Models: Robust Preference Optimization for Vision-Language Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00564"
tags: ["偏好优化", "噪声偏好", "视觉语言对齐"]
---

# Beyond Perfect Noise Models: Robust Preference Optimization for Vision-Language Alignment

提出面向视觉语言模型的鲁棒偏好优化框架，显式建模偏好噪声并结合自适应容噪优化，缓解多模态幻觉。

[阅读原文](https://arxiv.org/abs/2612.00564)

## 内容

arXiv:2612.00564v1 Announce Type: new
Abstract: Preference optimization has emerged as an effective approach for aligning foundation models with human preferences and mitigating hallucinations. However, existing methods often assume reliable preference annotations, overlooking the noise and ambiguity inherent in preference feedback. This challenge is particularly pronounced in multimodal settings, where preference errors may arise from visual ambiguity, language priors, and semantic confusion between candidate responses. While explicitly modeling preference corruption offers a principled approach to learning from noisy feedback, accurately characterizing the underlying noise mechanism remains challenging due to its complex and potentially instance-dependent nature. In this work, we propose a robust preference optimization framework for vision-language models (VLMs) that integrates explicit noise correction with adaptive noise-tolerant optimization, reducing reliance on the accuracy of the assumed corruption model. Experiments under varying levels of preference-label corruption evaluate the effectiveness of our framework in improving the robustness of vision-language alignment, visual grounding, and hallucination mitigation.
