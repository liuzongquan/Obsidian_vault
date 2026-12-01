---
title: "Evaluating the Diagnostic Robustness of Vision-Language Models Under Visual and Textual Perturbations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04885"
tags: ["VLM鲁棒性", "切片扰动", "诊断稳定性"]
---

# Evaluating the Diagnostic Robustness of Vision-Language Models Under Visual and Textual Perturbations

用脑MRI数据集施加切片顺序与标签位置扰动，发现VLM预测翻转率最高48.9%，标签重排不一致达67.8%。

[阅读原文](https://arxiv.org/abs/2608.04885)

## 内容

arXiv:2608.04885v2 Announce Type: replace-cross
Abstract: Standard accuracy metrics for VLMs often mask significant reliability failures in sensitive domains. In this work, we utilize a histopathology-confirmed brain MRI dataset to systematically assess the diagnostic robustness of four VLM families under controlled visual and textual perturbations. By reordering anatomical slices and swapping target label positions, we evaluate prediction stability under controlled presentation changes. Our results reveal significant vulnerabilities in presentation-order stability, with models exhibiting prediction flips in up to 48.9% of cases under simple sequence reversals. We further identify a strong sensitivity to textual ordering, where label reordering triggers inconsistent diagnoses in up to 67.8% of cases despite identical visual inputs. Evidence-ablation tests further reveal diagnostic overcommitment: models generate categorical diagnoses in up to 76.1% of cases after expert-annotated lesion slices are removed. These results show that aggregate accuracy can mask diagnostic instability under sequential presentation and textual framing. Our findings highlight the need for stability-based evaluation before VLMs are considered for safety-critical clinical applications.
