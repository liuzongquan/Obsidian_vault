---
title: "VeriLoop: Deterministic Evidence Gates and Path-Isolated Cross-Model Auditing for Autonomous Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38363"
tags: ["VeriLoop", "自主研究", "审计"]
---

# VeriLoop: Deterministic Evidence Gates and Path-Isolated Cross-Model Auditing for Autonomous Research

提出VeriLoop双层治理框架，用确定性证据门与跨模型审计检测自主研究Agent的数值和方法缺陷。

[阅读原文](https://arxiv.org/abs/2611.38363)

## 内容

arXiv:2611.38363v1 Announce Type: new
Abstract: Autonomous LLM research agents now write code, run experiments, and draft reports end to end, yet post-hoc audits reveal widespread numerical and methodological defects missed by standard AI review. Artifact- existence checks verify file presence without inspecting calculation bugs or unlogged statistics. Running frontier LLM auditors on every iteration is costly, and non-paired evaluations confound reviewer capability with execution drift. We present VeriLoop, an efficient dual-layer governance harness pairing a stdlib-only deterministic core (claim ledger, signed numerical provenance, Python AST gates, and log-to-LATEX binding) with read-only cross-model auditing, alongside a frozen SHA-256 benchmark for non-circular evaluation. Across paired trials on sixteen frozen workspaces under a unified post-audit rule, zero-cost mechanical gates block an in-sample 71.4% of defective workspaces before paid review. Read-only codex-cli auditing resolves remaining logic and inferential defects for 100.0% recall, quantifying the trade-off between strict hard-blocking yield (77.8%) and cascading Layer-1 diagnostics into Layer 2. On twenty-one unseen S CI I NTEGRITY-B ENCH scenarios (all eighteen completed runs verified clean), locked mechanical gates record zero AST false positives and a 0.69% number-level FPR. Applied externally at zero cost to seven official AI-R ESEARCHER showcase papers, VeriLoop flags twenty-five unlogged or log-exceeding table metrics across three papers with zero AST false positives across seventy-nine scripts. We release all artifacts, locked gates, forensic CSVs, and aggregators in https://github.com/shangliy/VeriLoop.
