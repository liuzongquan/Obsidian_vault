---
title: "DiploMat: Faithful Transcription Benchmark for Handwritten Arithmetic"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38852"
tags: ["DiploMat", "手写算术", "基准"]
---

# DiploMat: Faithful Transcription Benchmark for Handwritten Arithmetic

发布构造已知笔迹的手写错误等式基准，10个开源VLM中9个会把错误等式改写成算术正确答案。

[阅读原文](https://arxiv.org/abs/2611.38852)

## 内容

arXiv:2611.38852v1 Announce Type: new
Abstract: Vision-language models (VLMs) are used to transcribe and grade handwritten mathematics, where their reading should report what was written. To measure this, we introduce DiploMat, a benchmark of false handwritten equations such as $37\times 9=533$, composed from the recorded pen strokes of the CROHME competitions so that the written digits are known by construction, and a protocol that compares the observed count O of repairs, the transcriptions that change a written digit into the arithmetically correct one, against the count E that the reader's own digit confusions would predict. In a confirmatory test with held-out pairs whose criterion was fixed before the reading, 9 of 10 open VLMs repair false equations with the lower bound of O/E above 2; on clean renderings in the confusion-null test, repairs are 1.0-10.4% of readings of false equations. Further analyses locate the effect in the use of the arithmetic rather than in the reading of the glyph: a glyph that is read as written when only its digit is asked for is repaired when the whole equation is transcribed (10 of 10 VLMs, criterion fixed in advance); the same equations given as typed text are copied with at most 0.7% repairs; and preventing the generated positions from attending to the written operands lowers the context effect on same-glyph images in each of the 7 VLMs tested (post hoc), though on held-out pairs the reduction in O/E is resolved for only 1 of 7. GPT-6 Luna meets the criterion (O/E 7.69), and so does Claude Opus 5.5 (post hoc), whereas the test lacks power for GPT-6.1 Sol, which misreads too rarely. Under scan-like degradation only 7 of 10 VLMs meet the criterion, below the 8 required, and on photographed solutions the VLMs write the correct value in place of a wrong one in 7-32% of the readings, whereas an equally distant placebo value only 3 times, far below expectation, so the registered null is uncalibrated.
