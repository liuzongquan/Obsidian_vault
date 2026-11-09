---
title: "What Matters for LLM Persona Simulation: Signal Form in Cold-Start E-Commerce Advertising"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08840"
tags: ["人格模拟", "冷启动广告", "提示设计"]
---

# What Matters for LLM Persona Simulation: Signal Form in Cold-Start E-Commerce Advertising

用Google Ads真实广告数据识别影响LLM人格模拟的三类信号形式，MAE较最佳非LLM基线低51.3%。

[阅读原文](https://arxiv.org/abs/2611.08840)

## 内容

arXiv:2611.08840v1 Announce Type: cross
Abstract: Estimating advertising performance in cold-start settings is challenging because historical logs are unavailable before launch. Large language models (LLMs) offer a potential alternative by simulating persona-conditioned user responses, but it remains unclear which design choices actually drive LLM-based persona simulation. Using real Google Ads e-commerce campaign data across five demographic segments, we identify three signal-form dimensions that affect simulation quality: (i) a demographic anchor without noisy rich attributes, (ii) a relative qualitative banner-blindness signal rather than quantitative anchors, and (iii) prompt phrasing. On this campaign, our method attains an MAE of 24.9 and a MAPE of 26.1%, a 51.3% lower MAE than the best tested non-LLM baseline and 77.3% lower than an LLM configuration using explicit CTR anchors. Systematic ablations show that minimal demographic descriptions achieve lower mean error than richer persona configurations, while relative qualitative cues substantially outperform the tested quantitative anchors. We additionally compare these configurations with direct-prior and rule-based baselines and with alternative LLM configurations.
