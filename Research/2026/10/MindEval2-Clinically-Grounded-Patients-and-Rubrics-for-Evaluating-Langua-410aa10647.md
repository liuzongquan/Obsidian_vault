---
title: "MindEval2: Clinically Grounded Patients and Rubrics for Evaluating Language Models in Mental Health Support"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22314"
tags: ["MindEval2", "心理健康", "患者模拟"]
---

# MindEval2: Clinically Grounded Patients and Rubrics for Evaluating Language Models in Mental Health Support

提出心理健康评测框架MindEval2，与心理学家共建评分细则并配患者模拟器，评测18个模型发现引导校准是主要失败模式。

[阅读原文](https://arxiv.org/abs/2610.22314)

## 内容

arXiv:2610.22314v1 Announce Type: new
Abstract: With people increasingly turning to AI chatbots for mental health support, the need to evaluate these tools is becoming more pressing. Recent benchmarks attempt to mimic a realistic setting by simulating multi-turn interactions with synthetic patients and evaluating them with an LLM-as-a-judge. However, the usefulness of these methods is limited because simulated patients can be overly forthcoming and self-reflective, and judgments typically involve opaque Likert scales with unclear practical utility. To bridge these gaps, we introduce MindEval2, an evaluation framework that consists of two components: Mental Health Quality Rubrics (MHQR), for evaluation, and MindSim, for patient simulation. For MHQR, we collaborate with PhD-level psychologists to develop a set of rubrics that break down response quality into explicit operational criteria that are more interpretable and actionable than existing evaluation taxonomies. MindSim, in turn, is an LLM harness that combines carefully-designed patient profiles with tools, enabling more varied, challenging, and realistic interactions than existing baselines. The harness also contains a memory component that is updated between each interaction, enabling MindEval2 to model the longitudinal aspect of mental health. We evaluate 18 proprietary and open-weight models on MindEval2, finding that while frontier models have largely improved on issues related to surface level quality and boundaries, guidance calibration remains the dominant failure mode across all models, accounting for most of the quality gap.
