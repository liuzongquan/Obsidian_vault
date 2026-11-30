---
title: "Optimal Single-History Tokenization Disambiguation for Provably Secure Linguistic Steganography"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.17091"
tags: ["隐写术", "分词歧义", "coin projection"]
---

# Optimal Single-History Tokenization Disambiguation for Provably Secure Linguistic Steganography

证明单历史语言隐写须前缀无歧义并给出熵下界，提出coin projection使容量提升2.18到6.83倍。

[阅读原文](https://arxiv.org/abs/2611.17091)

## 内容

arXiv:2611.17091v2 Announce Type: replace
Abstract: Provably secure linguistic steganography assumes the receiver recovers the sender's tokens, but the channel carries only text, which can have several tokenizations. Existing fixes bias sampling, lose most capacity at large vocabularies, run the model on several tokenizations per step, or repair bit errors over a second text. We prove that for any universal scheme whose sender queries the language model only along the emitted token history, exactness and zero error across models force each key's candidate strings to be prefix-free at every step, however far ahead the receiver reads. Each step therefore loses at least the stop entropy, the graph entropy of deciding whether a token ends at a string that other candidates extend. Our scheme, coin projection, makes these stop decisions with shared randomness at one model call per token; it is exact and attains the bound. On English, Chinese and Japanese, at most 8 in 1,000 sampled tokens are tokenized non-canonically, yet the stop entropy takes 7.0-9.0% of the string entropy. Coin projection turns 2.18-6.83 times as much entropy into message bits as SyncPool at the full vocabulary, and carries 1.29-2.18 times its bits per token at each method's best vocabulary size. It decoded all 1,800 texts of the main comparison and, at the full vocabulary, came within 6.0-7.0 utilization points of a multi-history scheme making 4.13-4.74 calls per token.
