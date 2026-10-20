---
title: "Monsoon: Scalable Spontaneous Speech Collection for Low-Resource ASR in 50 Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26776"
tags: ["Monsoon", "语音语料", "50语种"]
---

# Monsoon: Scalable Spontaneous Speech Collection for Low-Resource ASR in 50 Languages

提出Monsoon语音采集框架，已在50种语言收集语音，微调Whisper对话基准WER降20-44点。

[阅读原文](https://arxiv.org/abs/2610.26776)

## 内容

arXiv:2610.26776v1 Announce Type: new
Abstract: For most languages, automatic speech recognition (ASR) is limited less by model architecture than by a lack of accurately transcribed spontaneous speech. We present Monsoon, a framework for collecting such data at scale. It elicits unscripted conversations between paired contributors, screens recordings with automated classifiers, corrects transcripts over five levels of human review, and selects segments for lexical and acoustic coverage. It has collected speech in 50 languages; we analyse seven 3,500-hour corpora. At equal volume, its quality stages reduce semantic word error rate (WER) by 10-39% relative to a conventional protocol. Compared with an architecture-matched baseline trained on public corpora, Whisper fine-tuned on Monsoon performs comparably on the baseline's own test sets and reduces semantic WER by 20-44 points on conversational benchmarks. The gains transfer to a second architecture and grow with data volume. We release the framework, its quality-control models, and the fine-tuned models.
