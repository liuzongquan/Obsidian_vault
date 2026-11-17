---
title: "LoopSkim: Lossless Multi-Depth Speculative Decoding for Looped Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19896"
tags: ["LoopSkim", "投机解码", "循环语言模型"]
---

# LoopSkim: Lossless Multi-Depth Speculative Decoding for Looped Language Models

提出LoopSkim，用深度作为验证器实现循环语言模型的无损多深度投机解码，平均加速1.73倍。

[阅读原文](https://arxiv.org/abs/2611.19896)

## 内容

arXiv:2611.19896v1 Announce Type: cross
Abstract: Looped language models such as Ouro and Raven apply one weight-shared block several times per token, so autoregressive decoding (AR) runs every loop of every token in sequence. Pipelined self-speculative decoders overlap these loops by drafting tokens from shallow readouts and verifying them at full depth. Yet every loop of a looped LM ends in a readout of the next token, and draft tokens pass through every depth anyway, so each depth can check them without an extra pass. We introduce LoopSkim, in which the depth of the pipeline is the verifier. Draft tokens copied from the context, as in prompt lookup decoding, enter after the first loops, any later readout that contradicts one replaces it at that depth, and only full-depth readouts commit tokens. LoopSkim fixes the random draws of every position in advance, so each check compares two tokens and decoding stays lossless in exact arithmetic under sampling for any number of checks and draft chains. Without training, its speedup over AR averages 1.73x that of LoopSpec across greedy decoding and sampling, and its checks between the first loops and full depth speed it up on every model. An optional draft head adds a second chain and raises this average to 1.99x.
