---
title: "VeRA: Verified Reasoning Data Augmentation at Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.13217"
tags: ["VeRA", "推理数据增强", "基准更新"]
---

# VeRA: Verified Reasoning Data Augmentation at Scale

提出VeRA，将基准题编译为可执行规范以生成新鲜验证题，缓解基准饱和与污染。

[阅读原文](https://arxiv.org/abs/2602.13217)

## 内容

arXiv:2602.13217v3 Announce Type: replace
Abstract: Static benchmarks wear out: their problems circulate widely and can enter training data, and their scores saturate as models improve. Renewing a benchmark requires new problems with reliable answers, which are expensive to write by hand at competition level. We introduce VeRA (Verified Reasoning Data Augmentation), in which a language model automatically compiles each benchmark problem into an executable specification: a question template, a generator of valid inputs, and a program that computes the answer. Once its programs pass automatic checks, a specification yields many fresh, code-labeled problems at almost no cost, and people are needed only to audit. VeRA-E (equivalent) draws new instances of the same computation. VeRA-H (hardened) modifies the computation to create harder problems where scores saturate; because code computes every answer, the language model that writes them never has to solve them. VeRA-H Pro keeps the hardest of up to five such candidates, as ranked by a judge. Across 16 frontier models, fresh instances of AIME 2024 problems lower accuracy from 84.46% to 70.25%, and every model drops. GSM8K and the less-circulated Beyond-AIME, compiled by the same pipeline, stay essentially unchanged, so the drop reflects familiarity with specific problems, not an artifact of rewriting. On the near-saturated AIME 2024 II problems, VeRA-H Pro lowers accuracy from 84.91% to 58.57%. Expert audits back the labels, with all 220 audited fresh instances accepted and 95.1% of hardened candidates usable after repair. Compiling all 1,319 GSM8K problems cost about USD 100. VeRA thus makes benchmarks renewable by construction: wherever code can compute the answer, a benchmark can be refreshed whenever its problems leak or models catch up.
