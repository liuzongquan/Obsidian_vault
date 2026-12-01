---
title: "OCRia-nano-1: Fast, Accurate CPU Parsing with 8.1M Parameters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38018"
tags: ["OCRia-nano-1", "8.1M参数", "CPU解析"]
---

# OCRia-nano-1: Fast, Accurate CPU Parsing with 8.1M Parameters

发布OCRia-nano-1，8.1M参数CPU文档解析管线，ParseBench-2得59.2分超Indra与Marker，16核每秒27.8页。

[阅读原文](https://arxiv.org/abs/2611.38018)

## 内容

arXiv:2611.38018v1 Announce Type: new
Abstract: Recent vision-language models achieve strong document parsing accuracy but are optimized for server-grade GPUs. Existing CPU parsers still lag in accuracy, particularly in reconstructing tables and layout. We present OCRia-nano-1, an 8.1M-parameter document parsing pipeline optimized for CPU inference. The pipeline combines native PDF extraction with small models for OCR and document structure. LiteParse extracts available text and geometry, invokes OCR where needed, and supplies spatial features to LayoutNet, a joint table and layout reconstruction model. OCRia-nano-1 outperforms Indra and Marker on four of five benchmarks at comparable CPU throughput. On ParseBench-2, it scores 59.2, compared with 55.1 for Indra and 52.5 for Marker. It processes 27.8 pages per second on 16 vCPUs, twice the throughput of LiteParse's default Tesseract configuration. Ablations show that joint table and layout reconstruction accounts for much of the accuracy gain, while larger OCR models provide only modest additional improvements. We release the model weights on Hugging Face under a modified OpenRAIL license, with LiteParse integration as an opt-in OCR backend.
