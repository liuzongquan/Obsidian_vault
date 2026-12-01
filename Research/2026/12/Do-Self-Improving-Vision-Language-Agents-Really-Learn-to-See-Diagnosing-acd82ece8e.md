---
title: "Do Self-Improving Vision-Language Agents Really Learn to See? Diagnosing and Mitigating Evidence Drift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39061"
tags: ["证据漂移", "VisionSI", "视觉智能体"]
---

# Do Self-Improving Vision-Language Agents Really Learn to See? Diagnosing and Mitigating Evidence Drift

发现视觉智能体自改进存在证据漂移，提出VisionSI可靠性感知视觉信用分配，在多个基线上提升答案准确率与证据IoU。

[阅读原文](https://arxiv.org/abs/2611.39061)

## 内容

arXiv:2611.39061v1 Announce Type: new
Abstract: Self-improvement (SI) and recursive self-improvement (RSI) enable vision-language agents to evolve their harnesses, including prompts, workflows, and reusable skills, without updating model weights. But do these agents learn to see better, or merely to answer better? We identify evidence drift: answer-only harness optimization can improve answer accuracy while degrading the localization of reported visual evidence. Across three vision-language models (VLMs), 3.8 percentage points of GEPA's 7.3 point accuracy gain persist under whole-image blurring, suggesting that answer-only optimization can reward textual shortcuts rather than improved visual observation. To mitigate evidence drift, we introduce VisionSI, which integrates reliability-aware visual credit assignment into existing SI and RSI methods without bounding-box supervision. Whole-image and region-specific visual interventions estimate the reliability of model-generated visual references, determining how much credit is assigned to reference agreement during harness selection. An auxiliary Visual-Coherent Batch Sampler facilitates the learning of reusable visual instructions. Across four VLMs, five visual domains, and ten SI and RSI baselines, integrating VisionSI into GEPA and Hyperagents improves average answer accuracy by 8.3 and 12.3 percentage points, respectively, with corresponding gains of 10.8 and 8.3 points in mean evidence IoU. These findings highlight the importance of visual grounding beyond answer accuracy in self-improving multimodal agents.
