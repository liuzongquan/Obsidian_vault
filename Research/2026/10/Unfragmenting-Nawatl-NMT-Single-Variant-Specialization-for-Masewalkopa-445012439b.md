---
title: "Unfragmenting Nawatl NMT: Single-Variant Specialization for Masewalkopa"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22110"
tags: ["Nawatl", "低资源翻译", "mT5"]
---

# Unfragmenting Nawatl NMT: Single-Variant Specialization for Masewalkopa

针对Nawatl单一变体Masewalkopa特化mT5-large，结合有限状态分析与回译，测试chrF++达58.20，量化后延迟降至1.8-2.6秒。

[阅读原文](https://arxiv.org/abs/2610.22110)

## 内容

arXiv:2610.22110v1 Announce Type: new
Abstract: In minoritized (low-resource) language technologies, a common response to data sparsity is to aggregate text across multiple varieties and treat the combined data as a single corpus. However, mixed corpora of closely related indigenous variants can produce an artificial register that is accountable to no single speaker community, a structural failure we call variant fragmentation. This issue is acute for minoritized languages native to Mexico, such as Nawatl. Building on a 70,000-pair multi-variant foundation, we specialize an mT5-large checkpoint to Masewalkopa (nhn), the Nawatl variety spoken in Santa Ana Tlacotenco. We curate 2,665 parallel pairs, reserve all sentence-level data for evaluation, and incorporate 192 elder-transcribed target sentences via asymmetric backtranslation. A custom finite-state analyzer reduces unanalyzed surface forms from 82.0% to 19.9% and supplies functional syntax tags as plain-text prefixes, allowing the model to reuse existing subword embeddings rather than relying on frozen special tokens. The resulting LoRA-v9c-b model achieves 58.46 dev chrF++ and 58.20/57.90 directional test chrF++. Finally, CTranslate2 int8 quantization reduces CPU latency from 137.5 to 1.8-2.6 seconds per request, enabling cost-bounded Cloud Run deployment.
