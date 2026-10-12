---
title: "FactoryBench: Evaluating Industrial Machine Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.07675"
tags: ["FactoryBench", "工业遥测", "时序理解"]
---

# FactoryBench: Evaluating Industrial Machine Understanding

提出FactoryBench，基于工业机器人遥测构建超7万问答，六个前沿LLM结构化任务均不超50%。

[阅读原文](https://arxiv.org/abs/2605.07675)

## 内容

arXiv:2605.07675v2 Announce Type: replace
Abstract: We introduce FactoryBench, a benchmark for evaluating time-series models and LLMs on machine understanding over industrial robotic telemetry. Q&A pairs are organized along four causal levels (state, intervention, counterfactual, decision) instantiating Pearl's ladder of causation, and span five answer formats: four structured formats are scored deterministically and free-form answers are scored by an LLM-as-judge voting protocol. We propose a scalable Q&A generation framework built around structured question templates, present FactoryWave (a dense, multitask, multivariate sensor dataset collected from a UR3 cobot and a KUKA KR10 industrial arm), and construct FactoryBench as a large-scale benchmark of over 70k Q&A items grounded in roughly 15k normalized episodes from FactoryWave, AURSAD, and voraus-AD. Zero-shot evaluation of six frontier LLMs shows that no model exceeds 50% on structured levels or 18% on decision-making, revealing a wide gap between current models and operational machine understanding.
