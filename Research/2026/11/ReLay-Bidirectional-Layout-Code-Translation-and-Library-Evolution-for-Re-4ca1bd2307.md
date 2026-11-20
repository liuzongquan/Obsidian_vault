---
title: "ReLay: Bidirectional Layout-Code Translation and Library Evolution for Reusable and Process-Portable Analog Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25328"
tags: ["ReLay", "模拟版图", "代码生成"]
---

# ReLay: Bidirectional Layout-Code Translation and Library Evolution for Reusable and Process-Portable Analog Design

提出ReLay双向版图-代码框架，从现有模拟版图恢复生成器程序并演化库，降低LLM智能体版图生成API成本。

[阅读原文](https://arxiv.org/abs/2611.25328)

## 内容

arXiv:2611.25328v1 Announce Type: cross
Abstract: Analog layout generators provide a programmable interface for design reuse and process migration, but their coverage is limited by handcrafted libraries. The designer knowledge embedded in complete layouts remains implicit in their geometry, making it difficult to capture in reusable generator libraries. We present ReLay, a bidirectional layout-code framework that recovers generator programs from existing layouts, enabling cross-PDK portability and parametric resizing of existing designs. Constructions that recur across recovered programs are promoted to library functions, so the library evolves as layouts accumulate. We also introduce the first layout-code benchmark: 1,050 hand-drawn layouts from 27 circuit families across three open-source PDKs, ranging from primitive cells to full chips. Learned functions account for 53-66% of layout-building calls in held-out layouts, demonstrating reuse beyond the learning corpus. Frontier LLM agents use ReLay to produce new layouts at 64-77% lower API cost per completed task than direct geometry generation, with comparable completion rates and electrical quality.
