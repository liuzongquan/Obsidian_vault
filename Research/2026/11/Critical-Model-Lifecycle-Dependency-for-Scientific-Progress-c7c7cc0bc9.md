---
title: "Critical Model Lifecycle Dependency for Scientific Progress"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37612"
tags: ["模型依赖", "可复现性", "ACL论文"]
---

# Critical Model Lifecycle Dependency for Scientific Progress

审计74,029篇ACL论文发现ChatGPT发布后近半使用闭源模型，71.6%涉及已弃用版本。

[阅读原文](https://arxiv.org/abs/2611.37612)

## 内容

arXiv:2611.37612v1 Announce Type: cross
Abstract: Large language models (LLMs) have become central instruments throughout the NLP research cycle, yet the most capable are built by a few companies and can be modified or withdrawn at any time. In this paper, we audit this dependence empirically across 74,029 published ACL Anthology papers (2018--2026), extracting every model each paper uses, together with the authors' affiliations and countries. Our results show that, since ChatGPT's release, nearly half of all papers run a closed model from OpenAI, Google, or Anthropic, with OpenAI models appearing in 95% of them. These instruments are already disappearing. Among closed model papers, 71.6% use at least one model version that has since been deprecated, and a third use one that has already been shut down, so their experiments can no longer be re-executed through any official interface. With no standard protocol for reporting model usage, only 14% of closed model mentions include an exact snapshot version, making the decay even harder to audit. Model usage also diffuses unevenly, stratified by institution, venue, geography, and wealth. We argue that reproducibility must become a reported property of every paper. To this end, we propose a model-usage checklist covering each model's exact version, access platform, lifecycle status, replicability-after-retirement plan, and cost, serving as a codebook for authors and reviewers of LLM-mediated science.
