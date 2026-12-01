---
title: "Scriptorium: An Agent Team That Writes the Paper, Checking Every Hand-off"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39546"
tags: ["Scriptorium", "论文写作Agent", "交接校验"]
---

# Scriptorium: An Agent Team That Writes the Paper, Checking Every Hand-off

提出30个专家Agent组成的论文写作团队，每次交接用代码校验，拦截85处错误。

[阅读原文](https://arxiv.org/abs/2611.39546)

## 内容

arXiv:2611.39546v1 Announce Type: new
Abstract: Language-model agents can now turn a research repository into a complete paper, but a draft that reads well is not a draft that is right: numbers drift from the data, citations describe a different paper, claims outgrow the experiments, and figures clip their own labels. We present Scriptorium, an open-source team of 30 specialist agents that writes the paper the way a lab would. Its teams work in parallel, and every hand-off is checked in code before the next agent builds on it: numbers recompute from the raw results, citations are read against the papers they cite, claims are audited against a ledger of what the data supports, and figures and pages are inspected at print size. For a top-tier venue, Scriptorium first learns how its recent papers on the same topic are written. From a small study and two vision studies it wrote CVPR-format papers in which every number recomputes; its checks stopped 85 errors and flagged every planted miscitation and overclaim. A hand audit of the finished papers found few wrong numbers but claims wider than the study, which Scriptorium now catches by recording what the study did not test. A writing agent is only as trustworthy as the hand-offs it checks.
