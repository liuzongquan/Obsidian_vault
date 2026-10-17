---
title: "ReviewPilot: A Multi-Agent System for Screening and Data Extraction in Systematic Reviews"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21042"
tags: ["ReviewPilot", "系统综述", "多智能体"]
---

# ReviewPilot: A Multi-Agent System for Screening and Data Extraction in Systematic Reviews

提出多智能体系统ReviewPilot自动化PRISMA流程，筛查宏F1达0.776、抽取F1达0.788且可溯源。

[阅读原文](https://arxiv.org/abs/2610.21042)

## 内容

arXiv:2610.21042v1 Announce Type: cross
Abstract: Systematic literature reviews follow the PRISMA process of screening scholarly works and extracting evidence from included studies. Deep research tools based on large language models (LLMs) can search and summarize the literature but do not record which studies are excluded or where extracted values come from. We develop a conversational multi-agent system called ReviewPilot that automates the PRISMA workflow from paper screening to information extraction. Researchers can tailor criteria and schemas through dialogue, and a project memory keeps their configurations and revisions. Each screening decision comes with its reason and each extracted value with its source. On epidemiological expert reviews, ReviewPilot outperforms a single-prompt LLM and AgentSLR across three LLMs, with screening macro F1 up to 0.776 and extraction F1 up to 0.788. Case studies in biomedicine and human-computer interaction show close agreement with human annotators, suggesting that ReviewPilot can transfer beyond epidemiology. Code is available at https://github.com/ZhaoqianXue/ReviewPilot.
