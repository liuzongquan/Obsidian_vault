---
title: "The Beyond Transcription Challenge: End-to-End Long Clinical Audio Summarization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39970"
tags: ["BeTraC", "临床音频摘要", "SOAP笔记"]
---

# The Beyond Transcription Challenge: End-to-End Long Clinical Audio Summarization

提出直接从长医患对话音频生成SOAP笔记的挑战赛，设轻量6B与重量36B两条赛道。

[阅读原文](https://arxiv.org/abs/2611.39970)

## 内容

arXiv:2611.39970v1 Announce Type: cross
Abstract: Recent open large audio language models perform well on short audio but struggle with long, multi-speaker conversations. Clinical documentation is a useful setting for evaluating this ability: in doctor-patient conversations, symptoms, medical history, examination findings, clinical assessments, and treatment plans are distributed across the conversation. In this setting, end-to-end models that generate SOAP notes directly from audio often add unsupported information or omit relevant details, and cascaded ASR-then-summarization pipelines are commonly reported to outperform them. We introduce the Beyond Transcription Challenge (BeTraC) to address this gap. Participating systems must generate SOAP notes directly from long doctor-patient conversation audio without intermediate transcription. BeTraC includes a Lightweight Track for a single end-to-end model with at most 6 billion parameters and a Heavyweight Track that allows multi-model systems, tools, and agent-based architectures with at most 36 billion parameters in total. Training data, in the form of synthetic doctor-patient conversation audio and SOAP pairs (Synth-DoPaCo), was provided to the teams. Official rankings used Open Medical Concept F1 on held-out Synth-DoPaCo, while post-competition evaluation assessed Faithfulness, Coverage, Structure, and Conciseness with an LLM judge and tested generalization to recorded OSCE interviews. Results showed strong transfer from synthetic to real data under both metrics. The two metrics agreed closely for high-scoring systems but diverged for low-scoring ones, exposing systematic blind spots in the automated metric.
