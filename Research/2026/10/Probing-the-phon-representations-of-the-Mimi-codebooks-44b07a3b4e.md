---
title: "Probing the phon* representations of the Mimi codebooks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35432"
tags: ["Mimi编解码", "音素表征", "PNMI"]
---

# Probing the phon* representations of the Mimi codebooks

用强制对齐、熵分析与音素归一互信息探查Mimi首个码本，PNMI达0.84，但音素由多个竞争token实现而非一一映射。

[阅读原文](https://arxiv.org/abs/2610.35432)

## 内容

arXiv:2610.35432v1 Announce Type: new
Abstract: Neural audio codecs are increasingly used to encode speech for integration with large language models. This paper investigates the phonetic representations in the first codebook (CB0) of the Mimi codec. ABX style evaluation is poorly suited to Mimi fixed 80 ms tokenization window, which often spans multiple phonemes; we instead use forced alignment, entropy analysis, and Phone-Normalized Mutual Information (PNMI). Using TIMIT speech (58/55 speakers, SA1/SA2), individual tokens are strongly associated with specific phonemes (PNMI = 0.84, above random), yet phonemes are realized by multiple competing tokens rather than a one-to-one mapping.
