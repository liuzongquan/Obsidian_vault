---
title: "ToolSmith: An Automatic Tool-Generation Framework for Multimodal Search Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31198"
tags: ["ToolSmith", "工具自动生成", "多模态搜索"]
---

# ToolSmith: An Automatic Tool-Generation Framework for Multimodal Search Agents

提出自动工具生成框架，在精简基础工具库上生长并复用新模块。

[阅读原文](https://arxiv.org/abs/2611.31198)

## 内容

arXiv:2611.31198v1 Announce Type: cross
Abstract: Recent multimodal search agents use reasoning, vision, and live web search across many turns to answer questions beyond parametric knowledge by orchestrating a small library of hand-crafted search and visual tools. However, the library is laborious to create and maintain, and frozen when new query types, evidence formats, and failure modes are encountered in the wild. Human practitioners, by contrast, cope with insufficient tools by fashioning new ones from familiar parts and reusing them across tasks. Inspired by this, we propose ToolSmith, an automatic tool-generation framework that grows and reuses modules on top of a lean base tool library. We evaluate ToolSmith on three in-domain multimodal search benchmarks and ten out-of-domain benchmarks under a VLM-as-a-Judge protocol. ToolSmith consistently improves over the base library across deployed agents of varying scales, with larger backbones reaping greater gains, demonstrating the scalability of the approach. Our code and data are available at https://threesr.github.io/toolsmith/.
