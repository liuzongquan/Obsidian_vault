---
title: "DIPSY: Evaluating Diagnostic Information Acquisition in LLM-Based Psychiatric Interviews"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38986"
tags: ["DIPSY", "精神科访谈", "信息获取"]
---

# DIPSY: Evaluating Diagnostic Information Acquisition in LLM-Based Psychiatric Interviews

提出DIPSY多轮精神科访谈评测框架，用患者模拟器追踪诊断信息获取，发现最终准确率相近的模型问诊效率差异大。

[阅读原文](https://arxiv.org/abs/2611.38986)

## 内容

arXiv:2611.38986v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly evaluated in multi-turn mental health assessment, where diagnosis depends not only on interpreting the information already available, but also on identifying what remains unknown and asking appropriate questions to obtain it. We refer to this capability as diagnostic information acquisition (DIA). However, existing mental health benchmarks typically present models with fixed diagnostic information and focus on final diagnostic outcomes, offering limited insight into how models acquire evidence through interaction. We introduce DIPSY, a controlled framework for evaluating DIA in multi-turn psychiatric interviews. DIPSY uses a profile-grounded patient simulator that selectively discloses diagnostic evidence in response to the doctor model's questions, allowing the acquisition process to be tracked throughout the dialogue. It evaluates the doctor along four dimensions: hypothesis quality, question quality, efficiency, and decision quality. Across multiple doctor LLMs and evaluation settings, we find that models with similar final accuracy exhibit substantial differences in hypothesis coverage, question effectiveness, interview efficiency, and evidence sufficiency.
