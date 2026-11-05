---
title: "Cognitive Bias Signatures in Search-Equipped LLM Agents: A Stage-Resolved Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05720"
tags: ["搜索智能体", "认知偏差", "阶段分析"]
---

# Cognitive Bias Signatures in Search-Equipped LLM Agents: A Stage-Resolved Analysis

控制搜索实验显示搜索型LLM智能体最终答案受初始证据顺序和死路历史影响。

[阅读原文](https://arxiv.org/abs/2611.05720)

## 内容

arXiv:2611.05720v1 Announce Type: new
Abstract: Search can help LLM agents correct mistakes, but their starting conditions may shape which evidence they find and use. Drawing on cognitive-bias paradigms, we develop a controlled search harness to examine result order, records of prior work, and initial hypotheses while holding each question and document collection fixed. Matched controls distinguish order effects from differences in document composition and the effects of failed work from context length. Across 10 models and 1,000 synthetic search worlds, we track queries, retrieved documents, document openings, and final answers. Our comparisons suggest that final answers are more sensitive to initial evidence order during active search than when all evidence is supplied in full. Dead-end histories can reduce strategy switching relative to matched neutral histories, indicating an effect beyond context length. Under wrong hypotheses, stage measurements distinguish reduced retrieval or opening from errors that persist after counter-evidence is opened. Exploratory interventions show that opening counter-evidence more often can coincide with lower accuracy, while accuracy can improve with little change in opening.
