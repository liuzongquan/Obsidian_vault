---
title: "From Volpiano to Pixels: 30,000 Lines of OMR Ground Truth for Medieval Chant"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16862"
tags: ["OMR", "中世纪圣咏", "Volpiano"]
---

# From Volpiano to Pixels: 30,000 Lines of OMR Ground Truth for Medieval Chant

构建三万行中世纪圣咏OMR真值数据，CRNN在测试集符号错误率9.6%。

[阅读原文](https://arxiv.org/abs/2610.16862)

## 内容

arXiv:2610.16862v1 Announce Type: new
Abstract: Optical music recognition (OMR) for medieval chant lacks training data linking manuscript images to musical symbols across notational families. Using existing Volpiano transcriptions from the Cantus Database, we created 30,567 image-target pairs from ten sources in eleven exports, including 339 verse fragments. Their target sequences contain 1,952,143 tokens. The pipeline locates staff systems, infers clefs and maps known pitches to staff positions. Six detector families handle the different layouts and notations. Where heuristics failed, two small U-Nets learned staff lines and clef letters from manual annotations. Reviews of sampled export lines found zero to four pitch or clef errors, but used different error definitions and do not provide a uniform audit of the corpus. A CRNN trained from scratch achieved a symbol error rate of 9.6 % on 3,086 test lines. The earlier model, trained mainly on Austrian sources of the 15th and 16th centuries, scored 45.3 %. In three separate training runs, each excluding one manuscript, error rates on the excluded manuscript were 21.5-31.0 %. Model-assisted alignment recovered a further 2,686 lines.
