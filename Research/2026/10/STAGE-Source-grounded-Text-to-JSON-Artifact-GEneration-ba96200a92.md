---
title: "STAGE: Source-grounded Text-to-JSON Artifact GEneration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.20072"
tags: ["STAGE", "Text-to-JSON", "数据生成"]
---

# STAGE: Source-grounded Text-to-JSON Artifact GEneration

提出STAGE文本转JSON数据生成管线，使Qwen3-4B精确匹配从31.37%升至74.27%。

[阅读原文](https://arxiv.org/abs/2606.20072)

## 内容

arXiv:2606.20072v2 Announce Type: replace
Abstract: From financial filings to clinical records, legacy industries rely heavily on long, unstructured documents to store high-value information. Reliably extracting this information into structured, machine-readable representations is a key prerequisite to making the contents accessible to automated systems. JSON is a natural target for such structured extraction, yet constructing reliable and scalable text-to-JSON training data remains challenging. To address this gap, we propose STAGE (Spreadsheet-grounded Text-to-JSON Artifact GEneration), a source-grounded data generation pipeline that constructs reports and JSON schema by using LLMs for scalable synthesis while validating ground-truth values against the underlying spreadsheet. Evaluations on STAGE-Eval, our source-grounded benchmark with an 851-example test set, show that STAGE produces stronger training data than existing approaches. This improves Qwen3-4B exact match from 31.37% to 74.27% and value accuracy from 45.46% to 90.69%.
