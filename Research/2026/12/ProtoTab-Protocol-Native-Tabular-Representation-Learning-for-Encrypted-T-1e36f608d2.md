---
title: "ProtoTab: Protocol-Native Tabular Representation Learning for Encrypted Traffic Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.10051"
tags: ["加密流量分类", "ProtoTab", "协议表"]
---

# ProtoTab: Protocol-Native Tabular Representation Learning for Encrypted Traffic Classification

提出ProtoTab，把加密流量建模为协议原生表格，Macro-F1超字节模型19-27点。

[阅读原文](https://arxiv.org/abs/2603.10051)

## 内容

arXiv:2603.10051v3 Announce Type: replace-cross
Abstract: Encrypted-traffic classification identifies applications and services from network flows without decrypting their contents. As encryption conceals more content and explicitly identity-bearing endpoint fields are withheld, a passive observer still sees protocol-header fields, packet order, and capture timestamps. These observations remain discriminative, but byte serialization obscures their protocol-defined field identities and temporal organization. We therefore formulate the task as protocol-native tabular representation learning: each flow is an ordered, typed packet-field table, with packets as rows, fields as columns, and flow-internal intervals along a temporal axis. ProtoTab encodes this structure through an admissible input-and-target schema, field-specific mappings, and dual-axis field/time attention. With matched observer inputs and the same raw unlabeled corpus, ProtoTab outperforms all four byte-form models across four benchmarks. It achieves 89.3\% and 83.8\% Macro-F1 on CipherSpectrum and TLS-120, exceeding the strongest matched byte baselines by 26.74 and 19.03 points. Most of each margin remains without pretraining.
