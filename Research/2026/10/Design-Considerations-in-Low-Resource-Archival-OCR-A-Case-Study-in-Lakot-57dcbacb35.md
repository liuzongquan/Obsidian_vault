---
title: "Design Considerations in Low-Resource Archival OCR: A Case Study in Lakota"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25440"
tags: ["Lakota OCR", "低资源OCR", "视觉语言模型"]
---

# Design Considerations in Low-Resource Archival OCR: A Case Study in Lakota

研究≤3B视觉语言模型用于拉科塔语档案OCR，35页微调将字符错误率从17.1%降至3.9%。

[阅读原文](https://arxiv.org/abs/2610.25440)

## 内容

arXiv:2610.25440v1 Announce Type: new
Abstract: Building and expanding access to digital archives supports language reclamation and creates lasting resources for community revitalization. Designing effective tools to support these efforts requires taking into account the community-, language-, and document-specific context. We investigate how small ($\leq$3B) vision-language models (VLMs) can be adapted as optical character recognition (OCR) tools for Lakota, a North American Indigenous language. In addition to benchmarking modeling approaches, we inspect four practical facets of low-resource archival OCR that arise in previous work and conversations with community members: constrained training budgets, segmentation noise, scan degradation, and orthographic variance. We demonstrate that fine-tuning VLMs for OCR post-correction on 35 pages of transcribed data decreases character error rate (CER) from 17.1 to 3.9\% on a bilingual corpus, and find that training only with nine pages increases CER by only 1.1\% over this. However, evaluating under realistic automatic segmentation nearly doubles the CER of the best-performing models, stressing the importance of taking realistic use cases into account. We hope this work encourages future research on developing language technologies grounded in the workflows and constraints of ongoing revitalization efforts.
