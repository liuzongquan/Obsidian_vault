---
title: "Can LLM Agents Efficiently Identify Appliance Faults? Insights From Diagnosing a Simulated Appliance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19291"
tags: ["CoffeeBench", "LLM故障诊断", "Agent效率"]
---

# Can LLM Agents Efficiently Identify Appliance Faults? Insights From Diagnosing a Simulated Appliance

提出CoffeeBench家电故障诊断任务，评测LLM Agent从传感器信息识别故障的能力，并分析诊断效率、弱模型表现与选择性预测启发式。

[阅读原文](https://arxiv.org/abs/2610.19291)

## 内容

arXiv:2610.19291v1 Announce Type: new
Abstract: In so-called "Industry 4.0," integrated sensors, analytics tools, and other digital technologies supplement industrial workflows, potentiating enhanced visibility and automation. Prognostics and health management (PHM) and natural language processing (NLP) practitioners alike have explored the application of large language models (LLMs) to industrial asset management, but many prior works' focus on exam-like benchmarks has limited their assessment of LLMs' ability to automate practical operations. Herein, we introduce CoffeeBench, a fault diagnostics task for LLM agents, using a simulated appliance. The LLMs we evaluate struggle to consistently identify faults from the sensor information alone, but the best-performing ones can iteratively refine the fault-option space to eventually obtain a successful diagnosis. Our subsequent analyses, therefore, focus on: differentiating models by diagnostic efficiency (RQ1); examining the lagging performance of the three worst models (RQ2); and identifying viable heuristics for selective prediction (RQ3), including that initial diagnostic uncertainty and LLM-judged soundness of reasoning are high-signal predictors of diagnostic success. In addition to our benchmark results (Section 3.1), we provide practical insights for improving the performance of the open-weight models on CoffeeBench, such as by explicitly tracking episode state on their behalf to reduce timeouts (Section 3.2) or applying a deliberation loop to refine diagnostic hypotheses (Section 3.3).
