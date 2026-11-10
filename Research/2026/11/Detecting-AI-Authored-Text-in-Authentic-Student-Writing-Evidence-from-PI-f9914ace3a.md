---
title: "Detecting AI-Authored Text in Authentic Student Writing: Evidence from PISA 2025"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12487"
tags: ["AI文本检测", "PISA 2025", "学生写作"]
---

# Detecting AI-Authored Text in Authentic Student Writing: Evidence from PISA 2025

论文利用PISA 2025带来源标注的学生作文评估AI文本检测器，学生风格改写后特征法检测器AI召回从0.92降至0.60。

[阅读原文](https://arxiv.org/abs/2611.12487)

## 内容

arXiv:2611.12487v1 Announce Type: new
Abstract: AI-text detectors reach near-perfect scores in evaluations that contrast fully human-written texts with texts generated from researcher-designed prompts. In authentic student writing, however, AI use is voluntary and often partial. We study this setting with the PISA 2025 FLA dataset, in which 15-year-olds in Germany wrote English argumentative essays with and without access to a gpt-4o-mini-based chatbot. Keystroke, clipboard and chat logs let us trace every character of the final essay to its origin. From this provenance, we derive text- and sentence-level labels for human-written, AI-generated and mixed text, and for text written after chatbot use without traceable AI material. We evaluate a feature-based detector and a classifier on frozen Llama-3.1-8B embeddings, both adapted from top-ranked shared-task systems. Both separate AI from human text reliably (macro-F1 up to 0.96 for texts and 0.95 for sentences), independently of spelling errors. The feature-based detector, however, relies on lexical complexity, which a simple student-style rewriting prompt removes (AI recall 0.92 $\to$ 0.60 with gpt-4o-mini, 0.41 with Qwen3). The embedding-based detector stays robust for whole texts (AI recall $\geq$ 0.94) but not for single sentences (AI recall as low as 0.59). Mixed text falls between the two classes, and text without traceable AI material is classified as human-written in about 95\% of texts.
