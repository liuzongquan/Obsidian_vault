---
title: "OCR-EDR: Rendering-Aware Diagnosis and Repair for Closed-Loop OCR Improvement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.03445"
tags: ["OCR-EDR", "公式识别", "渲染感知"]
---

# OCR-EDR: Rendering-Aware Diagnosis and Repair for Closed-Loop OCR Improvement

提出渲染感知OCR错误诊断与修复框架，比较源图、可编辑预测及其渲染并执行编辑，诊断准确率94.78%，公式Case-F1提升30.99个百分点。

[阅读原文](https://arxiv.org/abs/2609.03445)

## 内容

arXiv:2609.03445v2 Announce Type: replace
Abstract: Complex formulas and formula-rich text remain a bottleneck for document OCR: a small symbol or layout error can change mathematical meaning, while different source encodings can render identically. Aggregate OCR metrics do not localize these errors or guide their repair. We propose OCR-EDR (OCR Error Diagnosis and Repair), a rendering-aware framework that compares the source image, the editable OCR prediction, and its rendering. It preserves valid predictions, including rendering-equivalent ones, and applies executable edits to genuine errors before reassessing the updated rendering. We construct OCRErrBench from real text and formula predictions and train DocEDR to execute this loop. DocEDR achieves 94.78% diagnostic accuracy and restores visual consistency on 86.23% of erroneous OCRErrBench inputs. It raises formula Case-F1 by 30.99 percentage points over DOCR-Inspector-7B on DOCRcaseBench and improves full-set formula CDM by up to 7.11 points on UniMER-Test. On 4,760 external OmniDocBench text blocks, mean normalized edit distance decreases for all four parsers and fewer than 0.5% of blocks worsen for each parser.
