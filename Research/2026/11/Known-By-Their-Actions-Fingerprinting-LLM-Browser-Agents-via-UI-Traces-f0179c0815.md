---
title: "Known By Their Actions: Fingerprinting LLM Browser Agents via UI Traces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14786"
tags: ["浏览器Agent", "模型指纹", "UI轨迹"]
---

# Known By Their Actions: Fingerprinting LLM Browser Agents via UI Traces

发现被动JavaScript追踪Agent动作与时序可识别底层LLM，固定框架内F1最高96%。

[阅读原文](https://arxiv.org/abs/2605.14786)

## 内容

arXiv:2605.14786v2 Announce Type: replace-cross
Abstract: As LLM-based agents increasingly browse the web on users' behalf, a natural question arises: can websites passively identify which underlying model powers an agent? Doing so would represent a significant security risk, enabling targeted attacks tailored to known model vulnerabilities. Across 14 frontier LLMs and four web environments spanning information retrieval and shopping tasks, we show that an agent's actions and interaction timings, captured via a passive JavaScript tracker, are sufficient to identify the underlying model with up to 96\% F1 within a fixed harness. Although fingerprints are harness-specific, with cross-harness transfer falling to near chance, pooling traces across harnesses recovers model identification at 0.74 to 0.81 Macro-F1. We further show that strong classifiers can be trained from roughly one third of the available traces, and that identification improves steadily as more events are observed. Injecting randomised timing delays between actions substantially degrades classifier performance, but does not provide robust protection: a classifier retrained on delayed traces largely recovers performance. We release our code and a labelled corpus of agent traces at https://github.com/KabakaWilliam/known\_actions.
