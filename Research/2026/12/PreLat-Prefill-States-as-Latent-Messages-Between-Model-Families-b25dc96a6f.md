---
title: "PreLat: Prefill States as Latent Messages Between Model Families"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02983"
tags: ["PreLat", "潜空间通信", "prefill"]
---

# PreLat: Prefill States as Latent Messages Between Model Families

提出跨模型家族潜信道PreLat，用发送方单次prefill状态压缩为潜槽，多跳QA上用8-9倍更低延迟超越文本传递。

[阅读原文](https://arxiv.org/abs/2612.02983)

## 内容

arXiv:2612.02983v1 Announce Type: new
Abstract: Language models in multi-model systems usually exchange text, which any model can read but which must be decoded token by token. Latent channels avoid decoding, yet existing cross-family designs are typically trained per model pair, modify receiver internals, or keep most of their gains when messages are swapped with another example's. We present PreLat, a cross-family interface that builds messages directly from a sender's single question-conditioned prefill pass: a Perceiver-style encoder compresses the prefill states into latent slots, and a receiver-specific linear reader maps them into the input embeddings of a frozen receiver from another family. We train it by distilling the receiver's answers under the sender's best written candidate, so text guides training but is never decoded at inference. In multi-hop QA where only the sender sees the evidence (Llama-3.2-3B -> Gemma-3-4B), PreLat's gains depend on message content (35-64 F1 are lost when messages are swapped); it outperforms the base sender's text on HotpotQA, MuSiQue and 2WikiMultiHopQA and matches or exceeds text senders fine-tuned on the same messages, at 8.2-9.0x lower median single-request latency than 128-token text. Because the two sides are decoupled, a new model joins at O(1) training cost by training only its own interface: with new senders (Phi, Gemma, Falcon) and receivers (Mistral, Llama, OLMo), the nine pairs never trained together recover 0.72-0.88 of the text gain on held-out test splits, and training a new sender against a fixed two-model panel improves its link to receivers outside the panel at matched training steps in all four tests. Prefill states thus provide fast, reusable messages for cross-family information transfer.
