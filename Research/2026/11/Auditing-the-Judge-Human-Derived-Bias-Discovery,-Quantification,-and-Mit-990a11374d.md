---
title: "Auditing the Judge: Human-Derived Bias Discovery, Quantification, and Mitigation in LLM Judges"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33065"
tags: ["HUB-J", "LLM评委偏差", "偏差缓解"]
---

# Auditing the Judge: Human-Derived Bias Discovery, Quantification, and Mitigation in LLM Judges

提出HUB-J框架，利用人机判断分歧自动发现可解释偏差因子并量化强度，再用免训练回归校正，减少偏差导致的决策翻转。

[阅读原文](https://arxiv.org/abs/2611.33065)

## 内容

arXiv:2611.33065v1 Announce Type: new
Abstract: While Large Language Models (LLMs) are increasingly deployed as automated evaluators in evaluation and training pipelines, their judgements are often affected by systematic biases that conflict with human preferences. Although prior work has identified various biases and proposed methods for detecting and mitigating them, less attention has been paid to using human preferences to inform bias identification and mitigation. Moreover, these approaches rely heavily on pre-discovered bias lists, overlook bias strength, and depend on costly interventions. In this work, we propose HUB-J, an integrated framework based on human-derived bias factors that detects, quantifies, and mitigates biases in LLM-as-a-Judge systems. Our approach leverages human-LLM judgement disagreement cases to automatically discover interpretable bias factors, and utilizes agreement cases to quantify bias strength through controlled input modifications and resulting shifts in model decisions. Finally, building on these quantified biases, we introduce a lightweight, training-free regression-based mitigation strategy that estimates the influence of each bias factor on model judgments and corrects bias-influenced decisions by removing its estimated effect. Empirical results show that HUB-J uncovers both known and novel bias factors, reveals meaningful differences in model susceptibility, and consistently reduces bias-driven decision flips while generalizing across models.
