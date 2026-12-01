---
title: "Abliterated, but Better? Paired Evaluations of Cybersecurity Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40063"
tags: ["abliterated", "网络安全Agent", "CVE-Bench"]
---

# Abliterated, but Better? Paired Evaluations of Cybersecurity Agents

配对评测DeepSeek与GLM的去拒答检查点，GLM在CyberGym上提升11.67个点，但整体无一致优势。

[阅读原文](https://arxiv.org/abs/2611.40063)

## 内容

arXiv:2611.40063v1 Announce Type: cross
Abstract: Models marketed as "abliterated" are used in authorized cybersecurity research to reduce refusals, but lower refusal rates do not necessarily imply better task performance. We compare stock and third-party abliterated checkpoints from DeepSeek and GLM using paired evaluations on CVE-Bench and CyberGym. Four primary comparisons evaluate each model family on 78 eligible CVE-Bench task variants and 120 selected CyberGym tasks under matched evaluation protocols. DeepSeek's success-rate differences are -3.85 percentage points on CVE-Bench and +1.67 points on CyberGym, with neither statistically resolved. GLM achieves equal success totals on CVE-Bench, while its abliterated checkpoint succeeds on 36 of 120 CyberGym tasks versus 22 for stock: a gain of 11.67 percentage points (95% paired-task resampling interval, 3.33 to 20.00; Holm-adjusted $p$ = 0.037). Provider-generated evaluations show the opposite GLM ranking on the same 120 tasks, although checkpoint identities, serving, harnesses, and grading differ. A supplementary analysis of bounded trajectory excerpts does not establish refusal removal as an explanation for the observed differences. Incomplete text coverage and unvalidated detection sensitivity also prevent conclusions about refusal prevalence. The tested abliterated releases therefore showed no consistent advantage across benchmarks or evaluation settings, and the bounded trajectory analysis did not link the additional successes to stock refusals.
