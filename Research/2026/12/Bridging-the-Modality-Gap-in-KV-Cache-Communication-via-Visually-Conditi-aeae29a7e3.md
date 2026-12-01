---
title: "Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40679"
tags: ["Civil-Relay", "KV缓存", "多模态通信"]
---

# Bridging the Modality Gap in KV-Cache Communication via Visually Conditioned Planning

提出Civil-Relay视觉条件规划缓解KV缓存跨模态通信的注意力衰减，平均准确率提升7.21分。

[阅读原文](https://arxiv.org/abs/2611.40679)

## 内容

arXiv:2611.40679v1 Announce Type: new
Abstract: Inter-agent communication has become a key factor for the efficiency of growing multi-agent systems. KV-cache communication has recently emerged as a promising alternative, as it avoids the computational overhead of repeated prefill and enables layer-wise information propagation. However, we find that KV-cache communication severely degrades cross-modal performance in the VLM-to-LLM regime. We trace this failure to a persistent visual-language distribution gap in the transferred caches. This gap manifests as cross-modal attention decay, where the receiver under-attends to sender-provided visual states due to a mismatch between receiver queries and sender keys. Guided by this insight, we propose Conditioned-on Visual Language Cache Relay (Civil-Relay). Civil-Relay elicits a brief planning phase under visual context to encode additional information into the KV cache, which a lightweight projector then maps into the receiver's decoding prefix. Across five multimodal benchmarks and two model scales, Civil-Relay consistently outperforms existing methods, improving average accuracy by 7.21 and 4.82 points over naive KV-cache projection at 4B and 8B, respectively.
