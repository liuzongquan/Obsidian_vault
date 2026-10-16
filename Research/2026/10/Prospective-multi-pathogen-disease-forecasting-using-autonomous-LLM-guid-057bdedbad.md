---
title: "Prospective multi-pathogen disease forecasting using autonomous LLM-guided tree search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16238"
tags: ["ERA", "疾病预测", "LLM树搜索"]
---

# Prospective multi-pathogen disease forecasting using autonomous LLM-guided tree search

提出ERA系统用LLM引导树搜索自动生成流行病预测模型，CDC季末评估中集成模型排名第一并超越官方集成。

[阅读原文](https://arxiv.org/abs/2605.16238)

## 内容

arXiv:2605.16238v2 Announce Type: replace
Abstract: Probabilistic forecasting of infectious diseases is crucial for public health monitoring and preparedness but has historically relied on labor-intensive manual model curation by expert modeling teams. Bespoke development is an obstacle to scaling models to granular geographic resolutions or emerging pathogens. Here, we prospectively evaluate Empirical Research Assistance (ERA), an autonomous system that uses Large Language Model-guided tree search to iteratively generate, evaluate, and optimize executable forecasting software. ERA was primarily prompted with methodological approaches to implement, while in some instances it was tasked with developing forecasting approaches from scratch. In a fully prospective, real-time evaluation during the 2025-26 United States respiratory season, ERA generated methodologically diverse models for influenza, COVID-19, and respiratory syncytial virus (RSV). Aggregating a selection of these automatically-generated models yielded an ensemble that ranked first overall in official Centers for Disease Control and Prevention (CDC) post-season evaluations and outperformed the gold-standard CDC forecast ensembles across all three pathogens in a real-time prediction challenge. Additionally, ERA successfully navigated data-scarce scenarios for RSV. Controlled retrospective ablations allowed for additional explorations of the impact of optimization target and instruction-following on forecast accuracy. Preliminary experiments indicate that ERA's search optimization metric influences behavior of output forecasts, and using higher-tier language models in-search improves predictive performance. By autonomously generating interpretable code that creates epidemiologically relevant predictions, this framework provides a path toward rapidly scaling high-quality disease forecasting.
