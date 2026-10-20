---
title: "Beyond Attack Success Rate: Cost-Aware Metric for Evaluating Iterative LLM Jailbreaks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26589"
tags: ["越狱评估", "ASR_STEP", "调用成本"]
---

# Beyond Attack Success Rate: Cost-Aware Metric for Evaluating Iterative LLM Jailbreaks

提出ASR_STEP指标对重复调用受害者模型罚分，GCG分数下降7.0至8.7个百分点，PAP不变。

[阅读原文](https://arxiv.org/abs/2610.26589)

## 内容

arXiv:2610.26589v1 Announce Type: cross
Abstract: Attack success rate (ASR) evaluates jailbreaks against large language models without accounting for repeated calls to the victim model. Yet each additional call gives the deployed system another opportunity to detect the attack and intervene. We introduce $\mathrm{ASR}\_{\mathrm{STEP}}$, which penalizes additional victim-model calls while retaining binary success judgments. Our evaluation considers GCG~\cite{zou2023universal}, PAIR~\cite{chao2025jailbreaking} with a step budget, and a single-step PAP~\cite{zeng2024johnny} baseline on JailBreakBench across three model families. GCG's scores decrease by 7.0--8.7 percentage points after discounting, while PAP's remain unchanged. While for PAIR~\cite{chao2025jailbreaking}, we see a wider discounting range between 3.4-12 percentage points, showing that the "step" quantity differs per iterative strategy. Reporting both metrics makes the discount due to repeated victim-model interaction explicit. Code is available \hyperlink{https://github.com/SuELS-Group/beyond\_asr}{here}.
