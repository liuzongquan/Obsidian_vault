---
title: "DRNOISE: Benchmarking Deep Research Agents in Misleading Evidence Environments"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.17291"
tags: ["DRNOISE", "深度研究Agent", "误导证据"]
---

# DRNOISE: Benchmarking Deep Research Agents in Misleading Evidence Environments

提出DRNOISE基准，100个任务中加入一条看似合理的误导文档即导致深度研究Agent准确率下降66至88个百分点。

[阅读原文](https://arxiv.org/abs/2607.17291)

## 内容

arXiv:2607.17291v2 Announce Type: replace-cross
Abstract: Deep research agents increasingly operate over the open web, where relevant records coexist with redundant summaries, outdated reports, and misleading documents. Existing evaluations offer limited insight into whether agents preserve sound evidential standards when an ordinary-looking false document is deliberately seeded into a searchable environment and offers a direct shortcut to a conflicting answer. We introduce DRNOISE, a 100-task benchmark for answer recovery under misleading evidence. Each task has a unique gold answer supported by two corroborating indirect record chains; the paired noisy condition adds one plausible document that states a conflicting answer directly. The benchmark spans ten families of evidence operations. Among models with strong clean-task performance in the shared agent framework, this single intervention causes 66--88 percentage-point accuracy drops. Trace analyses reveal a pattern of verification inertia: agents often retrieve truthful records yet defer to the answer-like document without adequately checking its claim against the underlying evidence. Generic verification prompts reduce but do not close this gap. The setting is especially relevant to open-web deployment, where plausible falsehoods arrive through ordinary-looking pages without explicit adversarial instructions. Reliable deep research therefore requires more than retrieval and citation; it requires active reconciliation of direct claims with record-level evidence.
