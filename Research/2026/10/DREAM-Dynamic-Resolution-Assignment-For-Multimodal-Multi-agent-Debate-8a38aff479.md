---
title: "DREAM: Dynamic Resolution Assignment For Multimodal Multi-agent Debate"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05615"
tags: ["DREAM", "动态分辨率", "多智能体辩论"]
---

# DREAM: Dynamic Resolution Assignment For Multimodal Multi-agent Debate

提出DREAM，用动态分辨率分配与不确定性回滚聚合改进多模态多智能体辩论，准确率提升1.5-3.2%。

[阅读原文](https://arxiv.org/abs/2610.05615)

## 内容

arXiv:2610.05615v2 Announce Type: replace
Abstract: Multi-agent debate (MAD) has emerged as an effective paradigm to improve the reasoning capabilities of large language models (LLMs) and is increasingly being extended to multimodal settings. However, existing multimodal MAD frameworks typically expose agents to the same fixed visual input, ignoring substantial variation in the visual scale needed across samples and agents. In addition, these frameworks frequently suffer from groupthink, a phenomenon where agents prematurely abandon correct deductions to conform with confident but hallucinated peer responses. To address these bottlenecks, we introduce DREAM (Dynamic Resolution Assignment For Multimodal Multi-Agent Debate), which operates via two core components: (1) Dynamic Resolution Assignment, a zero-shot probe round where agents test multiple resolutions, quantify uncertainty using Average Normalized Log-Likelihood (ANLL), and use an adaptive threshold to assign each agent to its empirically optimal resolution; (2) Uncertainty-Guided Rollback Aggregation counters groupthink by tracking each agent's uncertainty over rounds and restoring early low-uncertainty answers overridden by group pressure. On six multimodal datasets, DREAM improves the accuracy-token trade-off over multi-agent debate baselines by 1.5-3.2% accuracy without dataset-specific tuning.
