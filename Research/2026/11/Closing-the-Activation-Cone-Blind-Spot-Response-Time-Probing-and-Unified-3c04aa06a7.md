---
title: "Closing the Activation-Cone Blind Spot: Response-Time Probing and Unified Defense"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.29441"
tags: ["激活锥盲点", "响应时探测", "安全防御"]
---

# Closing the Activation-Cone Blind Spot: Response-Time Probing and Unified Defense

指出单层激活对齐门控对预填充攻击盲区，提出响应时探测；v2声明v1实证结果不受支持。

[阅读原文](https://arxiv.org/abs/2606.29441)

## 内容

arXiv:2606.29441v2 Announce Type: replace-cross
Abstract: Note on v2 (Nov 2026): errors found in the evaluation code mean the empirical results reported in v1 are not supported; the theoretical corollary is unaffected. Details are in the notice on page 1 and in KNOWN\_ISSUES.md in the linked repository. We compare five inference-time safety paradigms (no defense, static steering, CAST, AlphaSteer, probe-gated steering) across seven instruction-tuned models (7-31B) and five attack types (GCG, AutoDAN, DeepInception, prefilling, intent laundering). We derive a corollary: any defense that gates intervention on a single layer's activation alignment with a benign reference (cone, subspace, or null-space) is blind to attacks that craft activations to lie inside that reference, whether checked at prompt time or per token. For prefilling attacks we propose response-time probing, a linear probe on the hidden state at the first generated tokens combined with a halt, and compose this halt with AlphaSteer's null-space steering. We also examine whether MMLU captures steering's utility cost and how the diversity of negative training sets affects probe false-positive rates. Code, attacks, and per-sample results are released.
