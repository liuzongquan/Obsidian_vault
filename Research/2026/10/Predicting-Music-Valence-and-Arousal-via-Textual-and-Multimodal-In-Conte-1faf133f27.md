---
title: "Predicting Music Valence and Arousal via Textual and Multimodal In-Context Learning in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31202"
tags: ["音乐情感", "上下文学习", "效价预测"]
---

# Predicting Music Valence and Arousal via Textual and Multimodal In-Context Learning in Large Language Models

用文本与多模态上下文学习修正小模型的情感初判，文本版在80示例下将效价R²从0.110提升至0.427。

[阅读原文](https://arxiv.org/abs/2610.31202)

## 内容

arXiv:2610.31202v1 Announce Type: cross
Abstract: While arousal can be reliably predicted from musical audio, emotional valence remains difficult to model due to its subjective and context-dependent nature. In this work, we investigate the potential of in-context learning (ICL) with large language models to advance continuous valence and arousal prediction. Rather than predicting emotion scores directly, our framework leverages contextual demonstrations from an auxiliary dataset to refine the initial predictions produced by a small, task-specific base model. We systematically evaluate a text-based ICL variant using lyrics and generated audio captions, alongside a multimodal variant that incorporates raw audio signals. Using the entire MER60 dataset strictly as a held-out test set, our experiments demonstrate substantial performance gains, particularly for valence. Text-based ICL improves the valence $R^2$ from 0.110 to 0.427 with 80 demonstration shots, while the multimodal variant achieves 0.346 with only 10 shots. These findings suggest that training-free ICL offers an effective inference-time strategy for current language models to predict continuous music emotion.
