---
title: "Measuring Hallucination in Large Language Models for Cyber Threat Intelligence: An Exploratory Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25590"
tags: ["幻觉测量", "威胁情报", "HalluVision"]
---

# Measuring Hallucination in Large Language Models for Cyber Threat Intelligence: An Exploratory Study

提出HalluVision框架，用4940篇安全文章测量LLM在威胁情报任务中的幻觉。

[阅读原文](https://arxiv.org/abs/2611.25590)

## 内容

arXiv:2611.25590v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used in cyber threat intelligence (CTI) tasks, such as summarization and question answering. However, they may produce hallucinations, false or misleading content not grounded in the source text, which can mislead analysts and corrupt downstream security decisions. This paper presents an exploratory measurement study of hallucinations in LLM-based CTI. We introduce HalluVision, a reproducible framework that generates LLM outputs, extracts domain-specific entities using a fine-tuned named entity recognition model, and evaluates factual consistency using multiple similarity metrics. Using 4,940 real-world cybersecurity articles, we measure hallucinations in outputs from two commercial LLMs and one open-weight LLM. Measurements are validated against 100 human-annotated outputs and two established faithfulness detectors. Results show that semantic similarity aligns with human judgments, whereas entity-based metrics exhibit limited agreement. Differences between models are concentrated in question answering, while entity extraction quality limits what entity-level metrics can reveal.
