---
title: "BanglaWild: An In-the-Wild Bengali Scene Text Recognition Benchmark for OCR and Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03884"
tags: ["BanglaWild", "孟加拉语OCR", "场景文本"]
---

# BanglaWild: An In-the-Wild Bengali Scene Text Recognition Benchmark for OCR and Vision-Language Models

发布BanglaWild孟加拉语场景文字基准，含2535张图像，评测15个VLM与3个OCR，约60%词错源于视觉误识。

[阅读原文](https://arxiv.org/abs/2608.03884)

## 内容

arXiv:2608.03884v2 Announce Type: replace-cross
Abstract: In-the-wild Bengali scene text recognition is largely unmeasured: existing resources target handwritten documents or constrained signboard parsing, report only aggregate edit-distance metrics, and evaluate either conventional OCR or VLMs, never both on the same in-the-wild data. We introduce BanglaWild, a benchmark of 2,535 Bengali scene text images, each paired with a verbatim gold transcription, two categorical axes, four diagnostic attributes, and an orthographically standard form where the in-image text deviates from canonical spelling. We evaluate fifteen VLMs and three conventional OCR systems under three prompting strategies, fine-tune 6 open-source models with LoRA, and complement edit-distance metrics with an LLM-as-a-Judge evaluation. Our results reveal a persistent gap in which larger models within the same family do not consistently outperform smaller ones. Our fifteen-class error taxonomy shows that ~60% of word-level errors in the strongest systems are consistent with visual mis-recognition, while conjunct-related errors contribute under 2%, challenging a long-standing assumption in Bengali OCR research; the same visual-dominant profile holds for EasyOCR, the one conventional baseline that reads Bengali reliably, before and after fine-tuning. Prompt language mainly affects cross-script drift and LoRA reduces catastrophic failures in weak models without lifting the ceiling on already competent ones. Code and data are available at https://github.com/SadabShiper/BanglaWild.
