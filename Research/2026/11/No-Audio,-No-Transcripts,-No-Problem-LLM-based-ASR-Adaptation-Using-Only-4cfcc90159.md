---
title: "No Audio, No Transcripts, No Problem: LLM-based ASR Adaptation Using Only Domain Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27434"
tags: ["ASR适配", "文档增强", "合成对话"]
---

# No Audio, No Transcripts, No Problem: LLM-based ASR Adaptation Using Only Domain Documents

研究仅用领域文档适配LLM语音识别，无需目标音频和转写，并发布文档基准。

[阅读原文](https://arxiv.org/abs/2611.27434)

## 内容

arXiv:2611.27434v1 Announce Type: cross
Abstract: Can a speech recognizer be adapted to a new domain with no target audio and no transcripts, using only written documentation? This is the realistic onboarding setting: a new customer hands over raw documentation, not the transcripts that text-only adaptation normally assumes. We turn a domain's documents into adaptation text in two ways, directly as written sentences or rendered by a large language model (LLM) into synthetic spoken dialogs, and feed them to a recently proposed denoising-based text-only adaptation method. We show that, across in-domain, out-of-domain, and cross-domain settings on two corpora, document-only adaptation can match or closely approach real transcriptions; whether written or conversational rendering is best depends on speaking style and the amount of text generated. To our knowledge, this is the first study of document-only adaptation of LLM-based ASR. As no existing corpus pairs audio, transcripts, and documents, we also built and released a document-grounded benchmark.
