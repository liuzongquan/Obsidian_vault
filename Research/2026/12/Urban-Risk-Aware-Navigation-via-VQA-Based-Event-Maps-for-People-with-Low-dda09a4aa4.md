---
title: "Urban Risk-Aware Navigation via VQA-Based Event Maps for People with Low Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11782"
tags: ["VQA", "风险事件地图", "低视力导航"]
---

# Urban Risk-Aware Navigation via VQA-Based Event Maps for People with Low Vision

提出基于VQA的框架，用视觉语言模型生成风险事件地图用于低视力行人离线路线评估，并构建89城市数据集与用户信任研究。

[阅读原文](https://arxiv.org/abs/2605.11782)

## 内容

arXiv:2605.11782v2 Announce Type: replace
Abstract: Urban navigation can be challenging for people with low vision, as pedestrians, potholes, trees and other sidewalk elements may pose difficult-to-detect hazards. In this work, we propose a VQA-based framework that leverages Vision-Language Models (VLMs) to generate risk event maps for offline pedestrian route risk assessment, rather than real-time walking instruction generation. A three-level hierarchical query structure enables fine-grained scene understanding without task-specific retraining, with each question generating a structured event describing an environmental element or potential hazard and its associated risk score. These events are spatially aggregated through a weighted scoring mechanism to classify street segments into four risk bands, producing risk event maps that highlight potentially hazardous route segments. We introduce a geographically diverse dataset spanning 89 cities across all continents, comprising over 4,800 annotated images and 95,000 answered questions. We benchmark five VQA models---ViLT, LLaVA, InstructBLIP, Qwen-VL, and Gemma-4---for urban hazard detection and risk assessment, with Gemma-4 achieving the best overall performance (F1-score of 0.71). We also conduct a user study with 20 participants using urban scenes captured with smart glasses across Barcelona, evaluating the agreement between participants' risk perceptions and the model's predictions, as well as their trust in its assessments.
