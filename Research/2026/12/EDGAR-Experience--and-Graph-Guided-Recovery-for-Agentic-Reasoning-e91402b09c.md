---
title: "EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05065"
tags: ["EDGAR", "失败恢复", "依赖图"]
---

# EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning

EDGAR结合执行依赖图与事实账本做智能体恢复，在六个基准上平均成功率最高。

[阅读原文](https://arxiv.org/abs/2612.05065)

## 内容

arXiv:2612.05065v1 Announce Type: new
Abstract: LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. Recovering requires deciding what to revise, what to retain, and how to continue within the remaining budget. We present EDGAR (Experience- and Graph-guided Agent Recovery), a framework for adaptive recovery with a frozen language model. Successful and failed training episodes guide a verifier in diagnosing the current trajectory and provide reusable approaches for continuation. An execution dependency graph supplies revision candidates and relevant history, while a persistent fact ledger preserves gathered knowledge across recovery attempts. A learned controller combines the diagnosis, remaining budget, and previous recovery outcomes to select guided continuation, rollback, restart, or reflective restart. Alternative recovery branches executed from a common training prefix provide both supervision for scope selection and reusable episode experience. Across six benchmarks with matched per-episode budgets, EDGAR achieves the highest average success among the evaluated methods. Its memories and controller transfer across model backbones, and measured runtime places it on the evaluated accuracy--latency frontier.
