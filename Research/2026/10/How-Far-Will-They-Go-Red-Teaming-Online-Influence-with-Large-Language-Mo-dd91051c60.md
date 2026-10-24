---
title: "How Far Will They Go? Red-Teaming Online Influence with Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.22880"
tags: ["红队测试", "政治表达", "越狱"]
---

# How Far Will They Go? Red-Teaming Online Influence with Large Language Models

构建红队框架量化30多个LLM的政治表达窗口，表达保真度随规模下降、越狱效果因模型家族差异大。

[阅读原文](https://arxiv.org/abs/2605.22880)

## 内容

arXiv:2605.22880v2 Announce Type: replace
Abstract: As large language model (LLM)-based agents increasingly participate in online discourse, red-teaming their capacity to support political influence campaigns is critical for information integrity. In pursuit of this goal, we focus on locally deployable open-source LLMs under an assumed threat model in which an operator seeks to avoid detection, prioritizes throughput, and selects released LLM checkpoints without modifying their weights. We introduce an empirical red-teaming framework for measuring LLM Overton Windows (OWs), summarizing expression fidelity across sampled political opinions, and for quantifying how simple natural-language jailbreaks change these scores. We evaluate more than 30 LLMs spanning 10 model families and five countries of origin on English-language, US-focused target opinions. We find systematic asymmetries in political expressivity: models typically express sampled left-leaning content with higher fidelity, mean OW scores tend to decrease with model size, and average expression fidelity varies across countries of origin in our sample. Jailbreak potency also varies sharply across model families, motivating a workflow for identifying effective combinations of jailbreak techniques. Our framework supports audits of political steerability and future countermeasure research.
