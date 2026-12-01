---
title: "Technical Report MEG2text: Beyond Alignment in Non-Invasive Brain-to-Text"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34686"
tags: ["MEG2text", "脑电解码", "Top-10准确率"]
---

# Technical Report MEG2text: Beyond Alignment in Non-Invasive Brain-to-Text

提出MEG2text非侵入式脑电到文本系统，LibriBrain100词排名Top-10平衡准确率64.12%，比MEG-XL高16.92点。

[阅读原文](https://arxiv.org/abs/2611.34686)

## 内容

arXiv:2611.34686v2 Announce Type: replace
Abstract: Non-invasive brain-to-text seeks to recover language from brain activity without surgery. A central challenge is turning learned brain-language representations into accurate word predictions. We present MEG2text, a decoding system that combines corrected training and evaluation, brain-text alignment, a class-balanced word readout, and target-word language-model fusion. On LibriBrain100's word-ranking task, MEG2text reaches 64.12% mean Top-10 balanced accuracy, improving on published MEG-XL by 16.92 percentage points across four corpora, with gains on each corpus. Controlled comparisons show that both implementation corrections and a learned readout contribute to this improvement. Candidate-level analysis reveals that some words receive informative scores yet consistently lose to competing candidates, while an identical-feature comparison shows that learning the classification rule improves decoding without changing the representation. These findings identify the decoding rule as a consequential part of non-invasive brain-to-text and show how system improvements can make better use of aligned neural features.
