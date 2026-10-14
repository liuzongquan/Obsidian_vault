---
title: "Agentic Clustering: Controllable Text Taxonomies via Multi-Agent Refinement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.01255"
tags: ["Agentic Clustering", "文本聚类", "多智能体"]
---

# Agentic Clustering: Controllable Text Taxonomies via Multi-Agent Refinement

提出多智能体文本聚类框架，动态适配语料，平均ARI较最强基线高47%。

[阅读原文](https://arxiv.org/abs/2606.01255)

## 内容

arXiv:2606.01255v2 Announce Type: replace
Abstract: Recent text-clustering methods use large language models to propose a cluster taxonomy from a corpus and then assign each text to it. These pipelines are fundamentally programmatic: the sequence of LLM calls and the rules for stopping, merging, and splitting clusters are fixed in code in advance, so they generalise poorly across corpora of different structure and cannot easily incorporate user-supplied constraints such as a target cluster count or a clustering intent. We propose an agentic alternative in which an orchestrator LLM inspects the state of the discovery process at each step and dispatches one of a small set of specialised agents -- proposer, synthesizer, auditor, investigator, and critic -- adapting the pipeline to the corpus rather than executing a fixed one. On seven public text-clustering benchmarks the method achieves state-of-the-art performance, beating the strongest prior baseline by 47% in mean ARI.
