---
title: "Beyond Attack Success Rate: Cost-Aware Metric for Evaluating Iterative LLM Jailbreaks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26589"
tags: ["越狱评测", "ASR_STEP", "成本感知"]
---

# Beyond Attack Success Rate: Cost-Aware Metric for Evaluating Iterative LLM Jailbreaks

论文提出计入调用次数的 ASR_STEP 指标，GCG 分数折扣后下降 7 至 8.7 个百分点。

[阅读原文](https://arxiv.org/abs/2610.26589)

## 内容

arXiv:2610.26589v2 Announce Type: replace-cross
Abstract: Attack success rate (ASR) evaluates jailbreaks against large language models without accounting for repeated calls to the victim model. Yet each additional call gives the deployed system another opportunity to detect the attack and intervene. We introduce $\mathrm{ASR}\_{\mathrm{STEP}}$, which penalizes additional victim-model calls while retaining binary success judgments. Our evaluation considers GCG, PAIR with a step budget, and a single-step PAP baseline on JailBreakBench across three model families. GCG's scores decrease by 7.0-8.7 percentage points after discounting, while PAP's remain unchanged. While for PAIR attack, we see a wider discounting range between 3.4-12 percentage points, showing that the "step" quantity differs per iterative strategy. Reporting both metrics makes the discount due to repeated victim-model interaction explicit. Code is available here: https://github.com/SuELS-Group/beyond\_asr.
