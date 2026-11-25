---
title: "Agentic Optimization: LLM Agents Select and Configure Algorithms for Engineering Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31275"
tags: ["Agentic优化", "多目标进化算法", "分子对接"]
---

# Agentic Optimization: LLM Agents Select and Configure Algorithms for Engineering Design

提出让LLM Agent在优化循环外读取自然语言问题描述来选择配置算法，四个工程基准与新冠分子对接任务中三个模型全面优于基线。

[阅读原文](https://arxiv.org/abs/2611.31275)

## 内容

arXiv:2611.31275v1 Announce Type: cross
Abstract: Engineers solving new multi-objective design problems commonly commit to a multi-objective evolutionary algorithm (MOEA) before seeing a result. The best MOEA differs from benchmark to benchmark. We propose agentic optimization, placing an LLM agent outside the optimization loop, where it reads a natural-language problem description to configure and launch algorithms, drawing on parametric knowledge rather than on a performance history that a novel problem lacks. We compare five LLMs in a fixed harness on four engineering benchmarks and a real-world SARS-CoV-2 molecular docking task, using hypervolume (HV) and IGD+ with multiple comparison-corrected tests. Three models (GPT, DeepSeek, Qwen) dominate every baseline on combined HV and IGD+, and each is significantly better than the best baseline on at least one benchmark, sometimes by applying the same baseline algorithm they surpass, showing the importance of both algorithm configuration and selection. Agent behavior is strongly model-dependent, but even the weakest agents dominate three of the four baselines overall.
