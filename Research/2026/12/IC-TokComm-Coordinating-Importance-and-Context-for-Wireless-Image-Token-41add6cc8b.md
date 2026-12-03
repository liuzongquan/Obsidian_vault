---
title: "IC-TokComm: Coordinating Importance and Context for Wireless Image Token Communication"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02960"
tags: ["图像Token通信", "LDPC", "无线传输"]
---

# IC-TokComm: Coordinating Importance and Context for Wireless Image Token Communication

提出IC-TokComm协调重要性感知保护与上下文解码，降低重建FID与Token错误率。

[阅读原文](https://arxiv.org/abs/2612.02960)

## 内容

arXiv:2612.02960v1 Announce Type: cross
Abstract: Uniform error protection can allocate redundancy inefficiently across image tokens with unequal reconstruction importance, while context-agnostic decoding leaves inter-token dependencies unexploited. This paper proposes IC-TokComm, a wireless image token communication framework that coordinates importance-aware token protection at the transmitter with context-aware reception. An importance-ordered token representation provides a common sequence for differentiated protection, autoregressive conditioning, and reconstruction. For token transmission, we formulate token grouping to minimize the total coded-bit length under importance-dependent protection requirements. A finite-blocklength-based coded-length model guides adaptive grouping and the assignment of different low-density parity-check (LDPC) code rates. For token reception, an autoregressive model extracts token-level contextual priors, which are incorporated into LDPC belief propagation through extrinsic message exchange. Groupwise cyclic redundancy checks govern acceptance of decoded groups, prior updates for failed groups, and selection of the tokens retained for reconstruction. Stronger protection of more important tokens can preserve reconstruction information and improve the reliability of the context used for recovering other tokens, while contextual decoding can increase the number of reliably retained tokens. Simulations on the ImageNet-1k validation set demonstrate that the proposed IC-TokComm framework achieves lower reconstruction Frechet inception distance and token error rate than the considered baselines while transmitting fewer coded bits.
