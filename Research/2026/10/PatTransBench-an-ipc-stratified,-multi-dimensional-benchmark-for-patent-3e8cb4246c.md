---
title: "PatTransBench: an ipc-stratified, multi-dimensional benchmark for patent machine translation evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16538"
tags: ["专利翻译", "评测协议", "量化影响"]
---

# PatTransBench: an ipc-stratified, multi-dimensional benchmark for patent machine translation evaluation

发布含12000条中英日韩专利翻译基准PatTransBench及四维评测协议，揭示量化效果的方向依赖性。

[阅读原文](https://arxiv.org/abs/2610.16538)

## 内容

arXiv:2610.16538v1 Announce Type: cross
Abstract: We present PatTransBench, a 12,000-item Chinese-English/Japanese/Korean patent machine translation (PatMT) benchmark with a four-dimensional evaluation protocol. The benchmark comprises 6,000 short-text (sentence/claim) and 6,000 long-text (paragraph) pairs, evenly split across three language pairs and both translation directions, built via IPC-section-stratified sampling and dualthreshold quality gating from upstream patent-family parallel corpora. The evaluation protocol spans literal n-gram overlap (BLEU, ROUGE-L, chrF), cross-lingual semantic textual similarity (CLSTS), 38-probe-language consistency testing, and serving performance under concurrency. A case study on PatMT2-7B and its fp8/AWQ4/AutoRound-4bit variants reveals direction-dependent quantization effects masked by aggregate scores and non-monotonic language-failure patterns across quantization schemes that are invisible to single-metric evaluation. We plan to release the benchmark, protocol, and case-study results upon publication to support reproducible PatMT evaluation.
