---
title: "Schemas That Hold: Verified Agentic Ingestion of Heterogeneous Scientific Tables into Relational Databases"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11045"
tags: ["Schema校验", "科学表格入库", "Agent流水线"]
---

# Schemas That Hold: Verified Agentic Ingestion of Heterogeneous Scientific Tables into Relational Databases

提出Agent提议、确定性代码验证、人工决策的入库流水线，五个数据集4540万数值零对账差异。

[阅读原文](https://arxiv.org/abs/2611.11045)

## 内容

arXiv:2611.11045v2 Announce Type: replace-cross
Abstract: Public scientific datasets rarely arrive analysis-ready: they come as folders of matrices, tables, and per-cohort files whose keys and encodings differ. A coding agent can load them, but the database it builds may corrupt data silently, enforce no keys or links, differ from run to run, and leave no audit trail. We present an ingestion pipeline built on one rule: LLM agents propose, deterministic code verifies, and humans decide. Agents see compact, citable evidence, never the full data; a verifier with 39 check types tests each proposal in two loops, one for structure and one for meaning; a human approves the schema and the load; and code quarantines what it cannot place and reconciles every row. On five public biomedical datasets, two held out, with five runs each, 10 of 25 first proposals failed a check and every failure was caught: the loops repaired nine and a one-line reviewer edit fixed the tenth. All 45.4 million values were loaded or quarantined with zero reconciliation gap, no planted data error passed silently, and one pipeline built differently shaped schemas without dataset-specific code. A general-purpose coding agent given the same folders preserved every value it loaded, but enforced keys and links in only 17 of 25 runs, built a different schema almost every time, stored a planted conflicting label as valid, and once reported success after loading nothing. The pipeline enforced the same keys, grains, and links in every run and recorded every decision, at similar cost ($0.18-0.54 per run).
