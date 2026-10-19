---
title: "ASR-Style Transcript Normalization Removes Useful Pragmatic Signal for Dialogue Act Classification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22934"
tags: ["转写归一化", "对话行为分类", "ASR"]
---

# ASR-Style Transcript Normalization Removes Useful Pragmatic Signal for Dialogue Act Classification

论文评估9种转写条件，发现过度归一化在15个神经模型组合上降低Macro-F1。

[阅读原文](https://arxiv.org/abs/2610.22934)

## 内容

arXiv:2610.22934v1 Announce Type: new
Abstract: Automatic speech recognition (ASR) pipelines often normalize transcripts by removing filled pauses and punctuation and expanding colloquial forms, potentially discarding cues useful for dialogue act classification. We evaluate nine transcript conditions across six classifiers (TF-IDF logistic regression, RoBERTa, BERT, ALBERT, GPT-2, and BiLSTM) and three conversational corpora (Switchboard, ICSI MRDA, and SLUE-HVB), supplemented by multi-seed experiments, normalization controls, and real-ASR evaluations. Across five random seeds, heavy normalization reduces Macro-F1 in all 15 neural model-corpus combinations under the original preprocessing protocols. Removal using the original filler and backchannel lexicon consistently degrades performance on MRDA and SLUE-HVB but produces mixed effects on Switchboard. Punctuation-aware TF-IDF experiments show that punctuation removal reduces Macro-F1 by 0.036 on Switchboard and 0.078 on MRDA, demonstrating that the original linear baseline's apparent insensitivity resulted from tokenization. Restricting filler removal to um, uh, and erm preserves degradation on MRDA but largely eliminates the SLUE-HVB effect, where the original lexicon removes class-defining backchannel expressions. These findings demonstrate that normalization effects depend on preprocessing definitions, feature extraction, and conversational context, supporting task-dependent rather than indiscriminate transcript normalization.
