---
title: "AgentCount: An Agentic Workflow for Traceable Colony Counting and Insight Generation from Agar Plate Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05398"
tags: ["AgentCount", "菌落计数", "SAM 3"]
---

# AgentCount: An Agentic Workflow for Traceable Colony Counting and Insight Generation from Agar Plate Images

提出开源智能体流程AgentCount，用SAM 3与LLM完成培养皿菌落计数与报告，241个已发表终点中97.6%吻合。

[阅读原文](https://arxiv.org/abs/2611.05398)

## 内容

arXiv:2611.05398v1 Announce Type: cross
Abstract: Colony counting is commonly used to evaluate microbial populations in food safety testing and microbiological studies. Despite its wide application, manual counting is time-consuming and operator-dependent, and the final count often lacks a record of the objects included in the measurement. To address these limitations, this study presents AgentCount, an open-source agentic workflow for colony counting and result interpretation from agar plate images. Plate photographs and plating metadata are processed through seven agents for image quality control, plate localisation, colony detection, counting, CFU calculation, validation, and reporting. Colony detection is performed using Segment Anything Model 3 (SAM 3) with multiple text prompts and morphology-based filtering. After that, replicate statistics are calculated and a large language model (LLM)-based agent is used to generate a results narrative. Intermediate outputs, including quality scores, segmentation masks, detections, and warnings, are retained to support review of the reported values. The workflow also extends to skill-guided analysis of archived microbial population data. In a retrospective comparison with two previously published studies, we benchmarked 241 published endpoints, including all 216 mean +- SD values of the meat-analogue pathogen tables; on the 168 endpoints with a complete n=6 replicate source, 164 (97.6%) agreed within 0.01 log10 units. Overall, AgentCount demonstrates the promising potential of agentic workflows for applications in applied microbiology.
