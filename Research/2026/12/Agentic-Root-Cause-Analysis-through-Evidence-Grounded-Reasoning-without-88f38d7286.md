---
title: "Agentic Root Cause Analysis through Evidence-Grounded Reasoning without Fault Samples"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.22385"
tags: ["AgentRCA", "根因分析", "数字孪生"]
---

# Agentic Root Cause Analysis through Evidence-Grounded Reasoning without Fault Samples

提出无需故障样本的AgentRCA框架，结合数字孪生与工具增强LLM给出可追溯的工业故障诊断。

[阅读原文](https://arxiv.org/abs/2607.22385)

## 内容

arXiv:2607.22385v2 Announce Type: replace
Abstract: Diagnosing the root cause of anomalies is essential for safe and reliable industrial operation. Despite extensive sensor instrumentation, identifying abnormal behavior and determining its underlying physical root cause remain challenging. Existing data-driven approaches aim to automate this process, but often provide limited justification for their diagnoses and rely on labeled examples of faulty operation that are scarce in industrial settings. To address this gap, we propose AgentRCA, an agentic framework for evidence-grounded root cause analysis. AgentRCA operates without labeled examples of faulty operation, using normal-operation data and natural-language descriptions of candidate fault mechanisms. Rather than learning fault-specific mappings, AgentRCA performs inference-time reasoning by combining a data-driven digital twin (modeling normal system behavior) with a tool-augmented large language model. The agent evaluates competing physical fault hypotheses using quantitative diagnostic evidence and engineering knowledge, producing ranked diagnoses with traceable, natural-language justifications. Evaluations on a real-world multiphase-flow facility and a large-scale chemical plant demonstrate competitive diagnostic performance when labeled fault data are scarce. Ablation studies highlight the importance of quantitative evidence and structured engineering knowledge. These results establish AgentRCA as a framework for diagnosing industrial faults from normal-operation data while making the evidence underlying each diagnosis explicit and inspectable. Code available at https://github.com/AmauryWEI/agentrca.
