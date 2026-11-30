---
title: "Are All Models Multimodal? Linear Bridges Connect Frozen Models Within, Not Outside, Their Training Subspaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36942"
tags: ["线性桥接", "冻结模型", "语音适配"]
---

# Are All Models Multimodal? Linear Bridges Connect Frozen Models Within, Not Outside, Their Training Subspaces

实验显示独立训练模型间的线性桥接只在其拟合的输入与任务上有效，语音到语言模型单层线性可达2.98%WER。

[阅读原文](https://arxiv.org/abs/2611.36942)

## 内容

arXiv:2611.36942v1 Announce Type: cross
Abstract: Connecting a new input modality or a new language model normally requires training a connector for each pair. If the input-embedding spaces of independently trained models are linearly related, connectors could be computed in closed form or reused. We test this hypothesis across three experiments with all encoders and language models frozen: (1) transplanting vocabulary embeddings across model families, tokenizers, and widths into a frozen target via closed-form least squares plus one radius scalar retains up to 77.48% PIQA (vs. 78.73% unmodified) with zero gradient steps; (2) a single normalized linear layer from a frozen speech encoder into a frozen language model, with no frame stacking and no hidden nonlinearity, trained on LibriSpeech, reaches 2.98% / 7.31% word error rate (clean / other) from Whisper-Small into Gemma-3-4B-IT, below Whisper-Small's own decoder used zero-shot (4.05% / 8.36%); (3) chaining a speech adapter with a linear bridge into a second language model succeeds when the bridge is fit on that adapter's soft-prompt outputs (3.22% / 7.53% composed WER) but fails when fit on vocabulary tokens or text (0.00% of 628,167 decoded utterances below 50% WER, over all 113 configurations that never saw audio) and does not generalize to another speech encoder's adapter (14 of 16 cells fail completely) unless the bridge is fit on both adapters' outputs. Each linear map works on the inputs and the task it was fit on, and not on the others.
