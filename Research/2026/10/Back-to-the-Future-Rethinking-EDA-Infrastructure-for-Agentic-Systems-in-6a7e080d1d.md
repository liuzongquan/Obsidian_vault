---
title: "Back to the Future: Rethinking EDA Infrastructure for Agentic Systems in Chip Design Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06790"
tags: ["BTTF", "EDA验证", "多智能体"]
---

# Back to the Future: Rethinking EDA Infrastructure for Agentic Systems in Chip Design Verification

提出BTTF智能体框架，将仿真转储归一化为SQL库并支持自然语言查询，150条基准执行准确率95.33%。

[阅读原文](https://arxiv.org/abs/2610.06790)

## 内容

arXiv:2610.06790v2 Announce Type: replace
Abstract: The unprecedented computational scale of modern artificial intelligence depends on complex, multi-billion-transistor Systems-on-Chip, yet the workflows that verify these chips remain stubbornly manual. Although Large Language Models (LLMs) have made rapid inroads into Electronic Design Automation (EDA), approximately 74.6% of existing studies target static Register-Transfer Level (RTL) code generation, leaving post-simulation verification and interactive waveform debugging largely untouched. We introduce Back-to-the-Future (BTTF), an end-to-end agentic framework that closes this infrastructural gap. BTTF distills massive, unstructured simulation dumps into a normalized relational SQLite database and couples it with a collaborative multi-agent orchestration engine that translates natural-language verification queries into schema-aware SQL while correlating signal anomalies with versioned RTL repositories. Across a 150-query benchmark, BTTF attains 95.33% execution accuracy, charting a practical path toward autonomous EDA verification.
