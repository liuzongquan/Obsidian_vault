---
title: "Measuring Risk, Not Harm: Detecting Psychological Harm Risk Factors in LLM Conversations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06806"
tags: ["心理风险", "风险因子检测", "LLM对话"]
---

# Measuring Risk, Not Harm: Detecting Psychological Harm Risk Factors in LLM Conversations

提出在回复层检测八类心理伤害风险因子，级联检测F1 0.79并将LLM评审调用减少97.1%。

[阅读原文](https://arxiv.org/abs/2611.06806)

## 内容

arXiv:2611.06806v1 Announce Type: new
Abstract: Psychological harms from interactions with large language models cannot be monitored directly because they may emerge over repeated interactions and depend strongly on subjective individual user context. We propose measuring risk, not harm: detecting observable AI behaviors that constitute risk factors for psychological harm at the AI response level and aggregating these signals to support longitudinal monitoring. We operationalize eight such behaviors and construct a synthetic multi-label corpus of 47,062 AI responses and 373,873 response-factor labels, with targeted human annotations for validation and evaluation. We then compare trained embedding-based classifiers, direct LLM judging, and a classifier--judge cascade. All detectors are model-agnostic and operate only on LLM outputs, requiring no access to internal model states. We apply these detectors to several out-of-distribution human-AI conversation data sets from prior research. On held-out human-labeled data, the best cascade achieves macro precision of 0.86, recall of 0.76, and F1 of 0.79. On WildChat, it reduces LLM-judge calls by 97.1\% relative to direct judging. On DelusionEval, risk-factor detections cluster within conversations. Together, our results show that response-level behavioral risk-factor detection can provide a scalable measurement layer for longitudinal psychological-safety monitoring without conflating observable AI behavior with latent user harm.
