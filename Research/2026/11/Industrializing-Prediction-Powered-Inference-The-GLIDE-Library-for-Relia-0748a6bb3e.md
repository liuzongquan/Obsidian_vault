---
title: "Industrializing Prediction-Powered Inference: The GLIDE Library for Reliable GenAI Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.31278"
tags: ["GLIDE", "预测驱动推断", "标注节省"]
---

# Industrializing Prediction-Powered Inference: The GLIDE Library for Reliable GenAI Evaluation

开源Python库GLIDE统一预测驱动推断的估计器与采样器，支持分层聚类与非均匀设计及 anytime-valid 置信序列，并给出智能体安全案例。

[阅读原文](https://arxiv.org/abs/2605.31278)

## 内容

arXiv:2605.31278v3 Announce Type: replace
Abstract: Auditing AI deployed in the public interest requires unbiased estimates with valid uncertainty, under affordable budgets for auditing institutions. Expert annotation is costly; LLM-as-judge proxies are biased. Prediction-powered inference (PPI) combines both into debiased estimates whose intervals stay valid however poor the proxy, but its methods are scattered across papers under partial implementations. We introduce GLIDE, an open-source Python library unifying PPI estimators and samplers under a scipy-style API specialized to mean estimation, covering stratified, clustered, non-uniform and multi-proxy designs under both central-limit and bootstrap confidence intervals. The same primitives extend to post-deployment safety monitoring through anytime-valid confidence sequences, so a metric can be re-checked after every batch without inflating false-alarm probability. GLIDE ships with a Monte Carlo validation suite and an agent-safety case study showing substantial annotation savings at equivalent precision.
