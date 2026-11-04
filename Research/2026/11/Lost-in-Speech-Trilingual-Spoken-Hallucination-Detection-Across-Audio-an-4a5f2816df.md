---
title: "Lost in Speech: Trilingual Spoken Hallucination Detection Across Audio and Transcripts"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.24707"
tags: ["语音幻觉", "三语基准", "Gemma-3n"]
---

# Lost in Speech: Trilingual Spoken Hallucination Detection Across Audio and Transcripts

构建英俄哈三语语音幻觉检测基准，发现多模态解码器多数未超多数类基线。

[阅读原文](https://arxiv.org/abs/2608.24707)

## 内容

arXiv:2608.24707v3 Announce Type: replace
Abstract: While text-based hallucination detection is well studied, reference-free detection of factual alterations in speech remains underexplored, especially for low-resource languages. Our spoken benchmark comprises 12,013 English, Russian, and Kazakh news samples with three synthetic alteration types and three severity levels, pairing source articles with rewrites as text, synthesized audio, and ASR transcripts. We add 290 fact-checked misinformation items collected in Russian (225) and Kazakh (65), translated into the other language and rendered through the same TTS-ASR pipeline. We evaluate fine-tuned multilingual encoders and zero-shot multimodal decoders on text, transcripts, and audio. Detectors receive only target inputs without source articles or external evidence; the task evaluates reference-free classification rather than evidence-grounded verification. Encoder degradation from source text to transcripts generally tracks per-language ASR error on the binary task. Among decoders, only Gemma-3n exceeds the binary majority-class baseline in macro-F1, on transcripts only; the other four fall below their respective baselines. Comparisons between audio and transcripts are confounded by differences in evaluation coverage and class balance. Synthetic-trained detectors achieve 0.82--0.88 macro-F1 on real-world misinformation source text; Russian provenance analysis reveals veracity-related and model-dependent machine-style signals, a key confound in synthetic hallucination benchmarks.
