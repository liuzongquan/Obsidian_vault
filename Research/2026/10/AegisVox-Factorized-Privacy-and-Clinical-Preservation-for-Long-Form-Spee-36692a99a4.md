---
title: "AegisVox: Factorized Privacy and Clinical Preservation for Long-Form Speech"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14643"
tags: ["AegisVox", "临床语音", "隐私保护"]
---

# AegisVox: Factorized Privacy and Clinical Preservation for Long-Form Speech

论文提出AegisVox分解式框架，为临床语音分配替代音色并编辑身份片段，并比较TTS与编解码器两种实现。

[阅读原文](https://arxiv.org/abs/2610.14643)

## 内容

arXiv:2610.14643v1 Announce Type: new
Abstract: Clinical speech reveals identity through both spoken identifiers and voice, yet its pauses, delivery, and speaker roles can also carry useful clinical evidence. Protecting that speech therefore requires more than preserving its words. We present AegisVox, a factorized framework that assigns consistent surrogate voices and edits identifier-bearing turns using document-consistent replacements. Across 390 public simulated or non-patient conversations totaling 63.6 hours, a matched comparison of two speech renderers separates replacement realization from retained identifiers, speaker linkage, and clinical preservation. Text-to-speech rendering realizes 535/601 planned replacements versus 453/601 for the codec-based speech editor. However, similar aggregate clinical preservation conceals more model-labeled contradictions, and conversation-wide speaker scores conceal greater edited-speech linkage under a score-direction sensitivity analysis. Fresh transcription of original audio provides a reference for interpreting the clinical measurement chain; an independent judge tests sensitivity to model-based assessment. Better replacement realization can therefore coexist with worse clinical or speaker-linkage measurements. AegisVox supports use-specific evaluation of those tradeoffs, not a guarantee of identifier removal or clinical safety.
