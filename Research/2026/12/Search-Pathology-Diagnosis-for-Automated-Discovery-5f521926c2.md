---
title: "Search Pathology Diagnosis for Automated Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05687"
tags: ["搜索病理", "溯源超图", "自动发现"]
---

# Search Pathology Diagnosis for Automated Discovery

提出溯源超图抽象与冗余重发现、无依据下一步两类检测器，在Erdős最小重叠问题上以少28%解达同分。

[阅读原文](https://arxiv.org/abs/2612.05687)

## 内容

arXiv:2612.05687v1 Announce Type: new
Abstract: Automated Discovery Systems (ADSes) search for solution artifacts that optimize a task-specific metric. They are usually compared on the score of their best artifact, which reveals little about pathologies in the search. Reading the search trace can motivate targeted fixes and explain whether a change helped. We therefore introduce the provenance hypergraph, a system-agnostic abstraction for ADS search traces. A node is a generated solution; a directed hyperedge points from a set of prior solutions to the new solution they could have influenced. On this hypergraph, we define detectors that locate and count two search pathologies: redundant rediscovery (RR), an exploration failure, and poorly grounded next steps (PGNS), an exploitation failure. We release five meta-evaluation datasets for grading detector implementations, and nanodiscover, an open re-implementation of TTT-Discover. On the Erd\H{o}s minimum overlap problem, the detector readings helped us design a memory intervention that reaches the baseline's final score with 28% fewer solutions on the mean curve of three runs, and diagnose a second intervention that failed.
