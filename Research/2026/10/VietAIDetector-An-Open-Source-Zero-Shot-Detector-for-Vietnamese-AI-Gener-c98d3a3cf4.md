---
title: "VietAIDetector: An Open-Source Zero-Shot Detector for Vietnamese AI-Generated Text"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.25478"
tags: ["VietAIDetector", "AI文本检测", "越南语"]
---

# VietAIDetector: An Open-Source Zero-Shot Detector for Vietnamese AI-Generated Text

发布越南语AI生成文本零样本检测开源工具VietAIDetector，支持长文档与OCR。

[阅读原文](https://arxiv.org/abs/2608.25478)

## 内容

arXiv:2608.25478v2 Announce Type: replace
Abstract: Distinguishing AI-generated content from human-written text in Vietnamese remains difficult due to the limited availability of dedicated open-source tools. In this paper, we present VietAIDetector, an open-source software tool designed for practical Vietnamese AI-generated text detection. Operating on a zero-shot scoring engine derived from VietBinoculars~\cite{nguyen2025vietbinoculars}, the software requires no domain-specific retraining and accepts raw text, DOCX files, native PDF documents, and scanned PDFs via integrated optical character recognition. To handle long documents beyond conventional input lengths, the tool combines sliding-window chunking with document-level score aggregation. VietAIDetector offers an interactive Gradio web interface with configurable operating thresholds, including Youden's J statistic, the Closest Point approach, and a low false-positive rate criterion, with results exportable as downloadable PDF reports. Empirical validations confirm that this chunking pipeline mitigates threshold drift on multi-thousand-token documents while maintaining practical runtime throughput under GPU deployment. The tool is publicly available at https://github.com/trieuntu/VietAIDetector.
