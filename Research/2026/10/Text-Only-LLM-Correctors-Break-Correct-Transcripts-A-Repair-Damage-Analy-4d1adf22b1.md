---
title: "Text-Only LLM Correctors Break Correct Transcripts: A Repair-Damage Analysis of Audio Grounding in ASR Error Correction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30385"
tags: ["ASR纠错", "Gemini2.5", "音频接地"]
---

# Text-Only LLM Correctors Break Correct Transcripts: A Repair-Damage Analysis of Audio Grounding in ASR Error Correction

将WER分解为修复、损坏与插入，发现纯文本纠错会破坏13-32%已正确转写，接入音频后降至1-3%。

[阅读原文](https://arxiv.org/abs/2610.30385)

## 内容

arXiv:2610.30385v1 Announce Type: cross
Abstract: LLM correctors of ASR output are judged by aggregate WER, which hides what they fix and what they break. We decompose every WER change exactly into repaired tokens, damaged tokens and insertions, and use this to ask what the source audio adds to a corrector. We compare correction with and without the audio, for the model's own draft and for the output of an independent recogniser, on three corpora. With Gemini 2.5 Flash, text-only correction of its own draft breaks 13-32% of already-correct transcripts; with the audio, 1-3%. Damage falls in both settings. Repair falls against the own draft and rises against the recogniser. On medical dictation, kept insertions cancel the gain in net WER. The open-weight Voxtral, which rarely edits, does not show this pattern. Prompts differ between the two arms, so the contrasts bound the effect of the audio and do not isolate it.
