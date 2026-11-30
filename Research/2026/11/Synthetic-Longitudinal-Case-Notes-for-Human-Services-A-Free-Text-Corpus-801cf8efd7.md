---
title: "Synthetic Longitudinal Case Notes for Human Services: A Free-Text Corpus and Utility-Centered Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35249"
tags: ["合成病历", "人类服务", "隐私边界"]
---

# Synthetic Longitudinal Case Notes for Human Services: A Free-Text Corpus and Utility-Centered Evaluation

发布首个自由文本合成纵向人类服务个案记录语料，含87名合成来访者3137条记录，据此训练的主要需求分类器达真实记录上限宏F1的83%。

[阅读原文](https://arxiv.org/abs/2611.35249)

## 内容

arXiv:2611.35249v1 Announce Type: new
Abstract: Longitudinal human service case notes---progress records written after each client contact---accumulate needs, decisions, and trajectory over months or years, supporting trajectory reasoning, primary-need identification, and handoff summarization. Even after removing Personally Identifiable Information (PII), the longitudinal combination of events, services, and timing creates privacy risks that make such data hard to share. No free-text longitudinal human service case notes are public; closest precedents release tabular client records or single-encounter clinical notes. We release, to our knowledge, the first free-text synthetic longitudinal case note corpus for human services---3,137 notes across 87 synthetic clients---from a four-stage structured-first pipeline that learns distributions over a private case-management corpus and decouples sampling from generation behind an explicit, audited privacy boundary. A six-part utility evaluation (Parts A--F), a privacy sketch (Part G), and a caseworker pilot (N=8) support bounded utility for training, review, and benchmarking. A primary-need classifier trained on the synthetic corpus reaches 83% of the upper-bound macro-F1 on held-out real notes, vs. 51% for a direct-prompt baseline.
