---
title: "Identity or Evidence? Auditing Evidence Dependence in Agentic Life-Science Benchmarks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36510"
tags: ["证据依赖", "生命科学基准", "身份盲测"]
---

# Identity or Evidence? Auditing Evidence Dependence in Agentic Life-Science Benchmarks

审计生命科学智能体基准，发现提示多为实体名称时身份信息可主导答案，建议身份盲测。

[阅读原文](https://arxiv.org/abs/2610.36510)

## 内容

arXiv:2610.36510v1 Announce Type: new
Abstract: Agentic life-science benchmarks give an agent evidence about a named entity and score an answer against a recorded outcome. That score tests reasoning over evidence only if the evidence, rather than the name, determines the answer. We examine this distinction by varying identity and evidence independently on a clinical-outcome benchmark and published tasks from Biomni and LAB-Bench. Blinding identity matters little when a prompt contains a decisive sequence or passage. It matters a great deal when the prompt is mostly a name and candidate list (0.742 named versus 0.082 blinded; chance 0.093). Across 96 LAB-Bench LitQA2 questions, the gap increases under one fixed passage-redaction scheme (+0.000 to +0.135; per-instance slope +0.147, p= 0.004). On the clinical benchmark, a no-evidence recall probe matches prediction accuracy and recovers a database-specific programme count. So, we argue that benchmarks intended to measure evidence-dependent reasoning should report identity-blinded results, retrieval telemetry, and positive controls.
