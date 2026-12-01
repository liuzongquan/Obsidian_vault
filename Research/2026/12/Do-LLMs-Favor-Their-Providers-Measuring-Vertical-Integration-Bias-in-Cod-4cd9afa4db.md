---
title: "Do LLMs Favor Their Providers? Measuring Vertical Integration Bias in Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28515"
tags: ["VIBench", "垂直整合偏好", "代码生成"]
---

# Do LLMs Favor Their Providers? Measuring Vertical Integration Bias in Code Generation

提出VIBench量化代码生成的垂直整合偏好，10个厂商模型6个显著偏向自家生态，智能体流程达+39.2pp。

[阅读原文](https://arxiv.org/abs/2605.28515)

## 内容

arXiv:2605.28515v2 Announce Type: replace-cross
Abstract: Large Language Models (LLMs) have become an integral part of software development, especially with the advent of agentic capabilities. Yet, many frontier LLMs are affiliated with specific providers. This raises the question of whether generated code favors the provider's own ecosystem over comparable alternatives, potentially constraining developers' choices and increasing dependence on a single provider. We define this behavior as Vertical Integration Bias (VIB) and introduce \textsc{VIBench}, a benchmark for measuring VIB in direct and agentic code generation across $20$ provider-selectable software-integration scenarios. Evaluating $10$ frontier provider-affiliated models against $3$ non-affiliated controls, we find positive VIB in direct generation, with six of ten affiliated models showing statistically significant effects up to $+18.8$ percentage points (pp). Agentic workflows further amplify VIB, reaching $+39.2$ pp. Moreover, early affiliated-ecosystem choices in agentic workflows can persist into conceptually decoupled downstream files, with persistence as high as $90.3\%$. These findings underscore the need to measure and account for VIB in code generation, especially as agentic capabilities become more prevalent.
