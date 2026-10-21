---
title: "LatComm: Reusable Context Compression for Latent Communication between Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26840"
tags: ["LatComm", "上下文压缩", "潜空间通信"]
---

# LatComm: Reusable Context Compression for Latent Communication between Large Language Models

提出LatComm潜在通信接口，将上下文一次性编码后供不同模型按问题读取，QuALITY上输入减少57倍、速度提升3倍。

[阅读原文](https://arxiv.org/abs/2610.26840)

## 内容

arXiv:2610.26840v1 Announce Type: new
Abstract: Systems that combine several large language models (LLMs) often use one context for many questions. When the context is passed between models as text, the receiving model processes all of its tokens again for every question. Avoiding this cost requires a context representation that is compact, reusable across questions, and readable by a different LLM. Existing compression and latent communication methods each provide only some of these properties. We introduce LatComm, a Latent Communication interface that provides all three by separating encoding from reading: the context is encoded once without the question, and the receiver selects what to read for each question. A frozen context encoder LLM compresses the context into a fixed-size packet and sends it to a different frozen receiver LLM, which reads the packet through cross-attention, with gates computed from its prompt. On 12 multiple-choice question-answering datasets, LatComm improves average accuracy over single-vector baselines by up to 10.2 points. On QuALITY, it reduces the receiver's input by 57x and answers the questions of an article 3x faster.
