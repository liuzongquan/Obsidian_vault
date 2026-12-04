---
title: "TraceScope: Tracing Failures from Evidence to Decision in Upper-GI Endoscopy"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05242"
tags: ["TraceScope", "内镜基准", "多模态评测"]
---

# TraceScope: Tracing Failures from Evidence to Decision in Upper-GI Endoscopy

发布TraceScope上消化道内镜多模态基准，含9106个任务条目与22个模型评测，揭示局部读数与临床推理能力不连贯。

[阅读原文](https://arxiv.org/abs/2612.05242)

## 内容

arXiv:2612.05242v1 Announce Type: cross
Abstract: Upper-gastrointestinal (upper-GI) endoscopy spans local visual assessment, examination-level interpretation, and guideline-guided decision making. These tasks require different scopes of visual evidence, from compact, target-relevant views to distributed and often redundant examination-level context. Recent endoscopic benchmarks broaden clinical task coverage, yet task definition and evidence scope are commonly evaluated without systematic alignment. We introduce TraceScope, a report-grounded multimodal benchmark that aligns clinical tasks with their evidence requirements. Its main board contains 9,106 task-specific items from 4,893 examinations and 70,386 item--frame references. A shared clinical specification organizes six task families: site recognition, abnormal findings, finding attributes, report generation, diagnostic impression, and guideline reasoning. Across 22 multimodal models, the main board reveals a stage-selective capability profile: performance on local readouts does not extend uniformly to clinical composition, while reference-consistent reasoning remains separable from exact guideline decisions. Two complementary within-case analyses show that selected multi-image presentation consistently outperforms equal-count uniformly sampled video input, while making guideline-sign polarity explicit yields the largest positive fleet-level change along the clinical-state cascade. TraceScope enables interpretable assessment of clinical capabilities across the upper-GI workflow and controlled analysis of downstream decision sensitivity to visual and clinical information.
