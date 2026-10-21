---
title: "Abstract Compression of Conversational Audio Context for LLM-based ASR"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.26246"
tags: ["对话ASR", "抽象压缩", "多轮上下文"]
---

# Abstract Compression of Conversational Audio Context for LLM-based ASR

提出对话语音识别中的抽象压缩，将前轮音频压为固定潜变量token并保留转写文本。

[阅读原文](https://arxiv.org/abs/2603.26246)

## 内容

arXiv:2603.26246v2 Announce Type: replace-cross
Abstract: Standard LLM-based speech recognition systems process utterances in isolation, limiting their ability to leverage conversational context. Here we study whether multimodal context from prior turns improves LLM-based ASR and how to represent that context efficiently. We find that, after supervised multi-turn training, conversational context mainly helps with the recognition of contextual entities. However, conditioning on raw context is expensive because the prior-turn audio embedding sequence grows rapidly with conversation length. To address this, we propose Abstract Compression, a learned latent abstraction of prior-turn audio that replaces each prior-turn audio sequence with a fixed number of latent tokens while retaining corresponding transcripts explicitly. On both in-domain and out-of-domain test sets, the compression-enabled model recovers part of the gains of raw-context conditioning with a smaller prior-turn audio footprint. We also provide targeted analyses of the compression setup and its tradeoffs.
