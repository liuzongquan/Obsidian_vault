---
title: "An Agentic AI Workflow for Liver Lesion Segmentation and Structured Radiology Reporting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.34599"
tags: ["肝脏分割", "结构化报告", "Agentic AI"]
---

# An Agentic AI Workflow for Liver Lesion Segmentation and Structured Radiology Reporting

论文提出连接肝脏分割、量化与结构化报告的 agentic 流程，51 例 LiTS 肝脏 Dice 达 0.947。

[阅读原文](https://arxiv.org/abs/2610.34599)

## 内容

arXiv:2610.34599v3 Announce Type: replace
Abstract: Despite advances in automated liver lesion segmentation, a gap remains between image-derived predictions and clinically interpretable radiology reports. Bridging this gap requires quantitative measurements that are both reproducible and traceable. We present an evidence-grounded agentic AI framework that connects liver and lesion segmentation with deterministic quantification and structured reporting. TotalSegmentator-based nnU-Net models delineate the liver, Couinaud segments, and lesions, while computational tools extract volumes, dimensions, counts, and anatomical locations. A large language model (LLM) organizes these measurements into a predefined reporting schema, with numerical consistency checks against source measurements. On 51 LiTS cases, the segmentation stage achieved a liver Dice score of 0.947, lesion sensitivity of 75.6%, and positive predictive value of 68.9%. Exploratory screening of 25,494 MERLIN reports identified 10,208 (40.0%) with liver-related abnormalities. By connecting quantitative imaging evidence with agentic report generation, this work takes a step toward human-centered medical AI that prioritizes traceability and clinical relevance.
