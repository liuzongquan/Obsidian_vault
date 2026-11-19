---
title: "Ephyra: A Property-Based Testing Framework for the LLM Era"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23282"
tags: ["Ephyra", "属性测试", "Rust"]
---

# Ephyra: A Property-Based Testing Framework for the LLM Era

提出Rust属性测试库Ephyra，在14个开源系统中发现349个缺陷并报告300个。

[阅读原文](https://arxiv.org/abs/2611.23282)

## 内容

arXiv:2611.23282v1 Announce Type: cross
Abstract: Coding agents now write a growing share of software tests; however, property-based testing (PBT) libraries are designed with historical considerations. We present Ephyra, a PBT library in Rust built on three concepts: customizability, observability and generator synthesis. Ephyra lets users compose their own testing loops from generation, mutation and shrinking, and synthesize these components to satisfy functional predicates. Applying Ephyra to 14 open source systems, we have found 349 bugs and reported 300 of them, in database management systems (SQLite, Turso, PostgreSQL, DuckDB, DataFusion), the verified policy engine (Cedar), the SQL equivalence prover (QED), the URL parser used in Node.js (ada-url), reimplementations of existing open source systems in Rust (coreutils, brush, gitoxide), and compilers (binaryen, OCaml, and OxCaml).
