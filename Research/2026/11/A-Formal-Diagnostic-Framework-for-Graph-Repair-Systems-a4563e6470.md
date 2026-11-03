---
title: "A Formal Diagnostic Framework for Graph Repair Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.22419"
tags: ["图修复", "重写系统", "诊断框架"]
---

# A Formal Diagnostic Framework for Graph Repair Systems

提出基于抽象重写系统的图修复诊断框架，可系统注入模式违规并能细粒度区分各修复方法表现。

[阅读原文](https://arxiv.org/abs/2507.22419)

## 内容

arXiv:2507.22419v2 Announce Type: replace-cross
Abstract: Graph-based data representations excel at capturing relations among entities, e.g., for semantic web, artificial intelligence, or database applications, and their utility depends critically on their quality, usually enforced via graph schemas. These schemas are often violated, e.g., during data ingestion, calling for repair actions to achieve compliance. This paper presents a formal diagnostic framework for graph repair methods. Current methods often lack rigor and generality, since they rely on ad hoc test datasets. Our method starts, instead, from a compliant graph and uses an abstract rewriting system to systematically introduce schema violations while ensuring provable coverage of the constraints in the schema. We apply the framework to several repair methods, including those based on large language models, and assess their performance across multiple metrics. Results show that our framework effectively differentiates the performance of different methods across various constraints, highlighting the importance of fine-grained, systematic tools for graph repair.
