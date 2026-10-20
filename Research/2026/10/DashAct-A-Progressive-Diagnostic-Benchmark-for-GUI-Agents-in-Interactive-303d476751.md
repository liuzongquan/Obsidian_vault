---
title: "DashAct: A Progressive Diagnostic Benchmark for GUI Agents in Interactive Dashboard Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32385"
tags: ["DashAct", "GUI Agent", "仪表盘"]
---

# DashAct: A Progressive Diagnostic Benchmark for GUI Agents in Interactive Dashboard Analysis

发布DashAct渐进诊断基准，含348条仪表盘交互轨迹，分层评估GUI智能体执行、动作与定位。

[阅读原文](https://arxiv.org/abs/2609.32385)

## 内容

arXiv:2609.32385v2 Announce Type: replace-cross
Abstract: Interactive dashboards require users to reveal and connect evidence across stateful interactions. Although graphical user interface (GUI) agents could automate this process, existing dashboard benchmarks primarily report final answers or task success. They provide limited insight into whether failures arise from maintaining the analytical process, selecting actions, or grounding visual targets. We introduce DashAct, a progressive diagnostic benchmark that evaluates the same annotated dashboard interactions under systematically varied contextual and spatial support. DashAct contains 348 human-verified interaction trajectories with milestone dependencies and hierarchical target annotations. Its three stages evaluate end-to-end execution, verified-context action prediction, and target-conditioned grounding under four visual conditions. Aligned action and spatial annotations connect outcomes across these settings, providing diagnostic evidence for interpreting online failures. Experiments reveal persistent difficulties in action prediction and fine-grained grounding, alongside model-dependent responses to contextual and spatial support. A Qwen-based adaptation study further improves target localization and online Milestone Coverage, illustrating how DashAct can guide practical agent improvements.
