---
title: "RAM-Net: Linear-Time Sequence Modeling with Sparsely Addressable State"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.11958"
tags: ["RAM-Net", "稀疏寻址", "线性注意力"]
---

# RAM-Net: Linear-Time Sequence Modeling with Sparsely Addressable State

提出RAM-Net以稀疏地址槽位替代共享循环状态，长程检索优于Mamba2等基线。

[阅读原文](https://arxiv.org/abs/2602.11958)

## 内容

arXiv:2602.11958v3 Announce Type: replace-cross
Abstract: Linear attention offers an efficient alternative to full attention with a fixed-size recurrent state. However, this state is shared by all tokens, so information from distinct tokens becomes superposed within it and produces inter-token interference that degrades long-range fine-grained recall. To address this issue, we propose RAM-Net, which replaces dense access to a shared state with sparse address-based access. RAM-Net organizes the recurrent state as a fixed-size array of independent slots and uses an Address Decoder that maps each key or query into a sparse address, selecting a small subset of slots to write to or read from at each step. This design directs tokens with non-overlapping addresses to disjoint slots, suppressing inter-token interference, while keeping per-step state access dependent only on the number of selected slots rather than the total state size. Empirically, RAM-Net outperforms strong recurrent baselines on fine-grained long-range retrieval and achieves the lowest perplexity with competitive commonsense reasoning. It does so while accessing fewer state elements per step than all baselines, e.g., $8\times$ fewer than Mamba2.
