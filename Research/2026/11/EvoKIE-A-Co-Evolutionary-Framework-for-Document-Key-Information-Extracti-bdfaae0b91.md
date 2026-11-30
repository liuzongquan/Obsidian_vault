---
title: "EvoKIE: A Co-Evolutionary Framework for Document Key Information Extraction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35795"
tags: ["EvoKIE", "文档信息抽取", "协同进化"]
---

# EvoKIE: A Co-Evolutionary Framework for Document Key Information Extraction

提出EvoKIE协同进化框架，联合优化文档分组、路由器和抽取程序。

[阅读原文](https://arxiv.org/abs/2611.35795)

## 内容

arXiv:2611.35795v1 Announce Type: cross
Abstract: Document key information extraction (KIE) at enterprise scale demands accurate and scalable processing across diverse layouts. Many existing methods group documents by layout and reuse group-specific extraction programs to accommodate this diversity while enabling efficient extraction. However, predefined grouping criteria may not support both reliable routing and program reuse, limiting extraction accuracy. We propose EvoKIE, a co-evolutionary KIE framework that jointly refines document grouping, the router, and extraction programs. First, the framework uses routing and extraction failures to refine group boundaries, allowing document grouping to adapt to the performance of the router and extraction programs. Second, an agentic module optimization mechanism refines the router and synthesizes group-specific extraction programs as document grouping evolves. This co-evolution aligns document grouping with the router and extraction programs to improve extraction accuracy. Experiments on three diverse document datasets demonstrate consistent improvements in field-level F1 and substantial gains in document-level accuracy, with improvements of up to 27.67 percentage points over the strongest baselines.
