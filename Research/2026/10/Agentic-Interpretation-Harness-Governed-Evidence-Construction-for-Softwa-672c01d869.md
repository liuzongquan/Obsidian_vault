---
title: "Agentic Interpretation: Harness-Governed Evidence Construction for Software Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23996"
tags: ["AgInt", "SWE-bench-Live", "故障定位"]
---

# Agentic Interpretation: Harness-Governed Evidence Construction for Software Agents

提出harness治理的证据构建框架AgInt，在SWE-bench-Live、Defects4J等上提升补丁接受与故障定位指标并降低执行成本。

[阅读原文](https://arxiv.org/abs/2610.23996)

## 内容

arXiv:2610.23996v1 Announce Type: cross
Abstract: Software agents answer behavioral questions about code, such as whether a patch passes tests or which lines caused a failure. These tasks require repository-wide evidence, yet most scaffolds leave intermediate findings in free-form trajectories, making them hard to reuse and easy to disconnect from final answers. We present Agentic Interpretation (AgInt), a framework for harness-governed evidence construction. The model proposes typed records, while a deterministic harness admits, grades, and persists them, reports unresolved requirements, and licenses answers under task-specific rules. The resulting certificate gives the model persistent external state and leaves an auditable decision record. Formally, append-only certificate states form a grounding lattice ordered by record inclusion, where each admitted record extends the state by union.
We evaluate AgInt with four models on SWE-bench-Live and DeepSWE for patch acceptance and Defects4J and GitBug-Java for fault localization. AgInt outperforms the plain agent and Agentic Code Reasoning on all reported patch-acceptance metrics and ranks responsible lines higher while inspecting fewer irrelevant lines in fault localization. For GLM-5, reject-class F1 rises from 0.256 to 0.543 on SWE-bench-Live, All@1 rises from 0.140 to 0.400 on Defects4J, and wasted inspected lines fall from 31.5 to 11.7 on GitBug-Java. A matched-template control separates the mechanism: the persistent scaffold drives most fault-localization gains, while the certificate body and gate govern patch-acceptance calibration. With execution licensed, AgInt produces harness-reproduced witnesses for 293 of 475 null-dereference candidates versus 253 for a matched shell agent, and 62 of 117 resource-leak candidates versus 58. Across reported efficiency measurements, it uses 35% fewer executions and reduces cost per candidate by 59%.
