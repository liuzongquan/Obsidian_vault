---
title: "LatComm: Reusable Context Compression for Latent Communication between Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26840"
tags: ["LatComm", "上下文压缩", "跨模型通信"]
---

# LatComm: Reusable Context Compression for Latent Communication between Large Language Models

提出LatComm潜在通信接口，上下文只编码一次供另一模型按问题读取，QuALITY输入减少57倍。

[阅读原文](https://arxiv.org/abs/2610.26840)

## 内容

arXiv:2610.26840v1 Announce Type: cross
Abstract: Systems that combine several large language models (LLMs) often use one context for many questions. When the context is passed between models as text, the receiving model processes all of its tokens again for every question. Avoiding this cost requires a context representation that is compact, reusable across questions, and readable by a different LLM. Existing compression and latent communication methods each provide only some of these properties. We introduce LatComm, a Latent Communication interface that provides all three by separating encoding from reading: the context is encoded once without the question, and the receiver selects what to read for each question. A frozen context encoder LLM compresses the context into a fixed-size packet and sends it to a different frozen receiver LLM, which reads the packet through cross-attention, with gates computed from its prompt. On 12 multiple-choice question-answering datasets, LatComm improves average accuracy over single-vector baselines by up to 10.2 points. On QuALITY, it reduces the receiver's input by 57x and answers the questions of an article 3x faster.
