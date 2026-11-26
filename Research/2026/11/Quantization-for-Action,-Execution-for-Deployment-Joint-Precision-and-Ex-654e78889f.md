---
title: "Quantization for Action, Execution for Deployment: Joint Precision and Execution Selection for World Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30195"
tags: ["PTQ4WAM", "量化", "世界动作模型"]
---

# Quantization for Action, Execution for Deployment: Joint Precision and Execution Selection for World Action Models

提出联合选择逐层比特分配与执行路径的量化框架，15个负载中位任务分为FP32的99.2%，峰值显存中位降71.5%。

[阅读原文](https://arxiv.org/abs/2611.30195)

## 内容

arXiv:2611.30195v2 Announce Type: replace
Abstract: World action models guide robots by predicting the effects of actions or generating commands from observations. A model may compare hundreds of candidate futures before acting, repeatedly reading weights that must fit in device memory. Post-training quantization reduces the number of bits used to store pretrained weights, but a smaller model is not necessarily a deployable one: temporary tensors can exceed graphics processing unit (GPU) memory limits, while even small prediction errors can change the selected action. This creates two coupled challenges: identifying bit assignments that preserve task performance and determining which of them meet real execution constraints, without exhausting costly task trials. We present PTQ4WAM, a framework for choosing layer-wise bit assignments and execution routes under memory, latency and task-evaluation budgets. Calibration measurements guide candidate proposals, optionally with a language model agent. We profile full-model routes on the GPU before spending task trials on feasible assignments. Fusing group rescaling and reading visual history in place can make an otherwise infeasible assignment deployable. Across 15 workloads from four model families, the median task score is 99.2% of the corresponding 32-bit floating-point (FP32) score. On fixed GPU replays, the median speedup over FP32 is 2.36 times and the median reduction in peak allocated memory is 71.5%. The code will be released soon.
