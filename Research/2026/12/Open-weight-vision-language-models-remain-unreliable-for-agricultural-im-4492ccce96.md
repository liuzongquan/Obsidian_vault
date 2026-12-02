---
title: "Open-weight vision-language models remain unreliable for agricultural image understanding across 372 datasets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.15977"
tags: ["AgML", "农业诊断", "VLM评测"]
---

# Open-weight vision-language models remain unreliable for agricultural image understanding across 372 datasets

在372个农业数据集上评测8个开源VLM，最佳准确率仅54.9%，10张标注训练的YOLO11在多任务上全面领先。

[阅读原文](https://arxiv.org/abs/2512.15977)

## 内容

arXiv:2512.15977v4 Announce Type: replace
Abstract: Vision-language models (VLMs) are increasingly proposed as general-purpose tools for agricultural diagnosis, but their reliability is poorly understood. We benchmark eight recent open-weight VLMs on 372 agricultural datasets from the AgML collection: 220 classification, 105 object detection, 34 segmentation and 13 visual question answering datasets, or 32,456 items per model. Every classification image is asked as multiple choice with distractors from the same dataset (MCQA within) or other datasets (MCQA across), and as an open-ended question (OEQ) graded by an LLM judge. (1) No model is reliable. The best accuracy is 54.9% for MCQA across and 35.6% for OEQ, and at most 24.7% and 30.6% for detection and segmentation. A YOLO11 model trained on 10 labelled images per class beats the best VLM on every task it covers (77.3% top-1 classification). (2) The question format changes the result. Open-ended questions lower accuracy by 12.0-27.7 points, and same-dataset distractors by 3.2-7.6 points for seven of eight models, so multiple-choice scores overstate practical performance. (3) Models rarely notice when the correct answer is missing, and most pick a plausible wrong option more often than "None of the above". (4) Benchmark design choices are not neutral. Changing the share of questions whose correct class is removed from 30% to 10% or 50% shifts accuracy by up to 7.7 points and reorders the top models, and fuzzy string matching scores open-ended answers 4.7-17.4 points higher than the judge. (5) Aggregate accuracy is reproducible (standard deviation at most 1.1 points across seeds and 0.6 across option orders), but individual answers are not. Current open-weight VLMs are not yet suitable as standalone agricultural diagnostic systems, and multiple-choice scores should be reported with their format, option design and scoring. Code: https://github.com/Project-AgML/agml-bench
