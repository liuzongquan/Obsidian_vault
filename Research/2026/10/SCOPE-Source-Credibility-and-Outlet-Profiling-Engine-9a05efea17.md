---
title: "SCOPE: Source Credibility and Outlet Profiling Engine"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35929"
tags: ["SCOPE", "媒体画像", "多代理"]
---

# SCOPE: Source Credibility and Outlet Profiling Engine

SCOPE用多代理流程采集与分析新闻媒体，输出偏见、事实性与可信度画像。

[阅读原文](https://arxiv.org/abs/2610.35929)

## 内容

arXiv:2610.35929v1 Announce Type: cross
Abstract: We present SCOPE, a multi-agent system for profiling news media outlets with respect to bias, factuality, and credibility. Given an outlet URL, SCOPE coordinates specialized agents for article acquisition, content analysis, external evidence search, scoring, and report generation. The system follows an MBFC-style methodology while making intermediate evidence and agent outputs inspectable through a structured demonstration interface. On a benchmark of 200 media outlets, SCOPE outperforms LLM-only, article-only, search-only, and media-background-check baselines on most metrics, achieving the lowest bias and factuality MAE, perfect failed-fact-check detection, and the lowest factual error rate. These results suggest that decomposed, evidence-grounded agent workflows can support more transparent and reliable media profiling. Our code is available at https://github.com/mbaisbay/SCOPE, and a live demonstration at https://scope-demo.streamlit.app/.
