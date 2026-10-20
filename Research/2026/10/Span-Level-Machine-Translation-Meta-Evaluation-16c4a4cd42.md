---
title: "Span-Level Machine Translation Meta-Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.19921"
tags: ["机器翻译", "跨度评测", "MPP"]
---

# Span-Level Machine Translation Meta-Evaluation

研究机器翻译错误检测的跨度级元评测，提出部分重叠部分得分的MPP策略。

[阅读原文](https://arxiv.org/abs/2603.19921)

## 内容

arXiv:2603.19921v2 Announce Type: replace-cross
Abstract: Machine Translation (MT) and automatic MT evaluation have improved dramatically in recent years, enabling numerous novel applications. Automatic evaluation techniques have evolved from producing scalar quality scores to precisely locating translation errors and assigning them error categories and severity levels. However, it remains unclear how to reliably measure the evaluation capabilities of auto-evaluators that do error detection, as no established technique exists in the literature. This work investigates different implementations of span-level precision, recall, and F-score, showing that seemingly similar approaches can yield substantially different rankings, and that certain widely-used techniques are unsuitable for evaluating MT error detection. We propose "match with partial overlap and partial credit" (MPP) with micro-averaging as a robust meta-evaluation strategy and release code for its use publicly. Finally, we use MPP to assess the state of the art in MT error detection.
