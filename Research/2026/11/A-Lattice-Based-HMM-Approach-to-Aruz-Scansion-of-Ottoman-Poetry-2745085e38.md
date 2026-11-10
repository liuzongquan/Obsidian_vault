---
title: "A Lattice-Based HMM Approach to Aruz Scansion of Ottoman Poetry"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12691"
tags: ["奥斯曼诗歌", "aruz格律", "HMM"]
---

# A Lattice-Based HMM Approach to Aruz Scansion of Ottoman Poetry

论文用格点HMM做奥斯曼诗歌aruz格律识别与扫描对齐，测试集行级完全正确率77.6%，优于规则扫描器与神经标注器。

[阅读原文](https://arxiv.org/abs/2611.12691)

## 内容

arXiv:2611.12691v1 Announce Type: new
Abstract: Ottoman Divan poetry is composed in aruz, a quantitative meter based on the weights of syllables. The meter is sensitive to specific characters recorded in the original writing in the Arabic script. This work is concerned with automatic meter finding and scansion alignment for Ottoman Divan poetry, especially on modern Turkish spelling without the special diacritics that scholarly transliterations of Ottoman preserve. We define two tasks on this input, first identifying the meter used in the poem, and second aligning the meter's weights with the syllabification of the poem, identifying the flaws and freedoms the poet has taken along the way. We build a corpus of 52,000 lines split by poet, with scansion annotations for 500 test lines, and a robustness benchmark generated at the deviation rates measured on real web and OCR copies. Our model is a hidden Markov model over the positions of each meter, decoded over a lattice of every candidate path, and trained by EM from the printed meter, without scansion labels. On a held-out set it scans 77.6% of the test lines fully correctly, against 26.8% for the available rule-based scanner, 55.0% for a neural tagger trained with the same supervision and 63.6% for Claude Opus 5.5 few-shot. The code is open-sourced and the tool is released on the web.
