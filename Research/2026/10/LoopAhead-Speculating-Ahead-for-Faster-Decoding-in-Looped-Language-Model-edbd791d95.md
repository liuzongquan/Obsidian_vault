---
title: "LoopAhead: Speculating Ahead for Faster Decoding in Looped Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21594"
tags: ["LoopAhead", "推测解码", "循环Transformer"]
---

# LoopAhead: Speculating Ahead for Faster Decoding in Looped Language Models

LoopAhead为循环Transformer设计前瞻推测解码，最高达7.82倍解码加速且保持输出分布。

[阅读原文](https://arxiv.org/abs/2610.21594)

## 内容

arXiv:2610.21594v1 Announce Type: new
Abstract: Looped Transformers improve parameter efficiency by repeatedly applying the same Transformer layers. However, generating each token still involves sequential computation and repeated access to model weights, leading to high decoding latency. Recent pipelined self-speculative decoding methods reduce this delay by drafting tokens from early-loop predictions and asynchronously advancing tokens at different recurrent depths in the same batch, but they do not fully exploit early-loop features for longer lookahead and still spend computation verifying incorrect speculative branches. We introduce \method, a speculative decoding framework for looped transformers that enables earlier drafting of future tokens and assigns complementary roles to different recurrent depths. A lightweight lookahead drafter (LAD) predicts multiple future tokens with early-loop states, and deeper-loop feedback helps decide which draft branches to continue and which to pause, while the full-depth model makes the final token decisions. LoopAhead achieves up to 7.82x decoding speedup over autoregressive decoding while preserving the target model's output distribution.
