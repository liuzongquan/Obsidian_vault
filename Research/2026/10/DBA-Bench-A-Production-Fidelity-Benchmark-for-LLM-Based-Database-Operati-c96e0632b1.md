---
title: "DBA-Bench: A Production-Fidelity Benchmark for LLM-Based Database Operations Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.22165"
tags: ["DBA-Bench", "数据库智能体", "PostgreSQL"]
---

# DBA-Bench: A Production-Fidelity Benchmark for LLM-Based Database Operations Agents

发布DBA-Bench数据库运维智能体基准，在实时PostgreSQL与TiDB上评测，暴露诊断与安全修复之间的差距。

[阅读原文](https://arxiv.org/abs/2607.22165)

## 内容

arXiv:2607.22165v2 Announce Type: replace-cross
Abstract: LLM-based database agents show promise, but differences in task scope, testbeds, and success criteria hinder direct comparison. A shared benchmark must also preserve the operational conditions that determine whether diagnosis and remediation succeed in practice. We present DBA-Bench, guided by operational realism, outcome-first evaluation, and controlled scenario reproducibility. It evaluates agents in live PostgreSQL and distributed TiDB deployments with active workloads, stateful behavior, and multi-source observations. Success requires satisfying scenario-specific operational objectives without violating safety constraints. The primary evaluation covers 231 bounded scenarios across five operational domains, while 10 persistent scenarios extend evaluation to continued operation across interacting events. We evaluate eight automated baselines, including four frontier foundation models, two open-weight models, and two GPT-5.5-backed database agents. Our evaluation exposes gaps between diagnosis, effective remediation, and safe execution across both database systems. Agents can identify root causes yet fail to restore operational objectives. Even when objectives are restored, the executed actions can violate safety constraints. Persistent scenarios expose a gap between clearing individual blockers and sustaining business service: agents leave competing workloads uncoordinated and previously completed repairs unchecked after subsequent changes.
