---
title: "EchoRG: Anatomy-Aware Echo Interpretation and Grounded Report Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04843"
tags: ["EchoRG", "超声心动报告", "604项发现"]
---

# EchoRG: Anatomy-Aware Echo Interpretation and Grounded Report Generation

EchoRG用解剖结构token聚合多视图证据预测604项发现并生成接地报告，24项二分类中23项AUROC最优。

[阅读原文](https://arxiv.org/abs/2612.04843)

## 内容

arXiv:2612.04843v1 Announce Type: new
Abstract: Echocardiography (cardiac ultrasound, echo) is central to assessing cardiac structure and function. Interpreting an echo study is complex and labor-intensive, as it requires integrating 50-100 videos and still images acquired from different views and modalities, extracting hundreds of clinical findings, and writing a comprehensive clinical report. Automating this process could reduce clinician workload, but existing approaches either predict a limited set of findings or generate free-text reports directly from visual features, without an explicit interface for verifying clinical claims. We present EchoRG, an anatomy-aware framework for multi-view echocardiographic interpretation and findings-grounded report generation. EchoRG represents a study as a collection of heterogeneous visual files and uses learnable anatomical structure tokens with a soft view-anatomy prior to aggregate relevant evidence across views. It predicts 604 fine-grained clinical findings, an order of magnitude more than existing echocardiography models, and conditions report generation on these predictions. On 10,351 in-house studies, EchoRG achieves the highest AUROC on 23 of the 24 binary findings shared with echo-specific models and the lowest error on all 11 shared measurements, while other vision-language models remain near chance (mean AUROC $\leq$ 0.60 vs. 0.85 over 170 findings). On 7,073 external MIMIC-IV-Echo studies, EchoRG achieves the highest mean AUROC on shared findings. These results demonstrate EchoRG's potential for comprehensive and clinically interpretable echocardiographic analysis. Code is available at https://github.com/Glourier/EchoRG.
