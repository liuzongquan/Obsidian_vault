---
title: "SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39682"
tags: ["SimVLA 2.0", "视觉语言动作", "无语言预训练"]
---

# SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining

提出SimVLA 2.0不加载预训练语言组件，仅用动作监督学习指令条件，在六个操作域保持与语言预训练系统相当的性能。

[阅读原文](https://arxiv.org/abs/2611.39682)

## 内容

arXiv:2611.39682v1 Announce Type: new
Abstract: Vision-Language-Action policies typically retain pretrained language components, yet on finite, recurring task inventories the role of that retention is rarely tested directly. Action training itself can erode the competence a pretrained backbone contributes, and what remains often fails to transfer under meaning-preserving paraphrases. We therefore build the opposite end of the design space: instructions remain, but no pretrained language-side component is loaded. SimVLA 2.0 loads no language model, text encoder, or token embedding: a fixed, parameter-free mapping indexes randomly initialized embeddings learned solely from action supervision, and a joint action Transformer conditions a continuous action head on the embeddings and the pretrained vision encoder's features. Across seven benchmark evaluations spanning six manipulation domains, it remains within the range of recent language-pretrained systems---LIBERO 96.4%, LIBERO-PRO 96.5% under semantic instruction perturbations, CALVIN ABCD a 4.24 mean chain length, WidowX 91.7%, Google Robot 82.0%, and RoboTwin 2.0 Easy/Hard 94.0%/87.2%. On the BEHAVIOR-1K Public Validation split, SimVLA 2.0 achieves a Q-Score of 0.2450. Ablations separate the sources of performance: instruction conditioning is essential, pretrained token embeddings provide no consistent advantage over action-trained codes, and strong visual pretraining remains important.
