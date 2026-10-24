---
title: "Measuring the Verifier's Floor: How Much Apparent Rare-Word Text-to-Speech Error Is ASR Error?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31470"
tags: ["TTS评估", "ASR错误", "罕见词"]
---

# Measuring the Verifier's Floor: How Much Apparent Rare-Word Text-to-Speech Error Is ASR Error?

用人类录音测量ASR识别器在罕见词上的漏识，指出TTS评估中的词错误率含识别器自身误差。

[阅读原文](https://arxiv.org/abs/2610.31470)

## 内容

arXiv:2610.31470v1 Announce Type: cross
Abstract: Text-to-speech (TTS) is usually evaluated by transcribing its output with an automatic speech recognition (ASR) system, so the word error rate also counts recognizer errors. We measure these errors on human recordings of the test sentences. On LibriSpeech and FLEURS, the evaluation recognizer misses 33-67% of very rare words even in human speech, and all three recognizers miss 22-42%. Checking every word with two more recognizer families lowers the apparent TTS error on words that at least one recognizer hears two- to three-fold (very rare LibriSpeech words: from 10-13% to 3-5%), yet very rare words remain the hardest. Ignoring words the recognizer misses in human speech is biased: the other recognizers find TTS errors far more often on these words (4-6% vs. 0.2-0.3%) and overturn about half of the errors this mask keeps. As half of the remaining adjudicated errors may be spelling variants, a listening test is needed.
