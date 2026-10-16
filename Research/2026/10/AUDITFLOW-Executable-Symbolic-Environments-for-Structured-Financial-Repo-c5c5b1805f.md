---
title: "AUDITFLOW: Executable Symbolic Environments for Structured Financial Reporting Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.03031"
tags: ["AuditFlow", "财务报告", "XBRL"]
---

# AUDITFLOW: Executable Symbolic Environments for Structured Financial Reporting Verification

提出基于可执行符号环境的多智能体框架AuditFlow验证XBRL数值一致性，在1000例DQC违规集上达87.70%联合审计准确率。

[阅读原文](https://arxiv.org/abs/2606.03031)

## 内容

arXiv:2606.03031v2 Announce Type: replace
Abstract: Structured financial reporting verification requires connecting reported facts to accounting constraints, reconstructing expected values, and executing numerical checks. We study this problem through XBRL numerical consistency verification and introduce \textsc{AuditFlow}, a graph-grounded multi-agent framework built around an executable symbolic environment. The environment links a reusable US-GAAP taxonomy graph with filing-specific XBRL evidence and provides typed tools for retrieval, traversal, computation, and rule evaluation. Two specialized auditors investigate constraints and filing evidence, while a senior auditor coordinates disagreement-triggered refinement. Deterministic tools produce verification evidence; evidential aggregation combines structured reports, including agent-declared overrides, into final decisions. On a newly collected 1{,}000-instance evaluation set of engine-recorded DQC violations, \textsc{AuditFlow} achieves $87.70\%$ joint audit accuracy with Claude Sonnet 4.6, compared with $68.60\%$ for Single Agent and $86.70\%$ for Checker-only. Component and coverage analyses identify executable verification as the main source of accuracy, while additional gains from agent judgment depend on the backbone and checker coverage.
