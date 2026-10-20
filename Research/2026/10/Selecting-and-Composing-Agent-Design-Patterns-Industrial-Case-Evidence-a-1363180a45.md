---
title: "Selecting and Composing Agent Design Patterns: Industrial Case Evidence and Controlled Reference-System Experiments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25629"
tags: ["Agent设计模式", "组合契约", "工业案例"]
---

# Selecting and Composing Agent Design Patterns: Industrial Case Evidence and Controlled Reference-System Experiments

结合工业案例与故障注入实验，给出Agent模式选择与组合的证据化流程。

[阅读原文](https://arxiv.org/abs/2610.25629)

## 内容

arXiv:2610.25629v1 Announce Type: cross
Abstract: Agent pattern catalogs describe architectural alternatives, but engineers also need evidence for selecting and composing them. We extend a cognitive-function--execution-topology framework with an evidence-driven selection procedure and explicit composition contracts. The study combines two industrial case accounts, a contributor's collaboration design, seven practitioner workshops, and executable fault-injection experiments. Three local reference systems use SQLite state, shared artifact files, and a file-backed map-publication surrogate. A 2 x 2 ablation separates function-specific contracts from execution controls across 36 scenario families, with ten input variants per family. Under equal family weighting, composition correctly completes or safely refuses 11 of 12 families in each system, compared with 2, 2, and 1 for the simple baselines. These are constructed challenge-suite results, not production success rates. Recovery without consumer-side verification increases false-success cases in the map surrogate. All composed systems still fail a boundary case in which trusted evidence is wrong. An audit of a frozen six-arm language-model pilot reproduces its scores but confirms an evaluator-dependent ranking reversal. The contribution connects industrial failure, pattern selection, executable treatment, external acceptance, and revision. Selection is demonstrated rather than evaluated against an alternative procedure; catalog admission rests on separate criteria. The results support bounded composition mechanisms, not a claim that the framework improves engineers' design decisions over an equally informative conventional method.
