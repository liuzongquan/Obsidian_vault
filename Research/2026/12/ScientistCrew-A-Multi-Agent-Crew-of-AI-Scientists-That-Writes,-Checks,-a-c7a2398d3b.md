---
title: "ScientistCrew: A Multi-Agent Crew of AI Scientists That Writes, Checks, and Polishes Your Paper"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39546"
tags: ["ScientistCrew", "多智能体", "论文写作"]
---

# ScientistCrew: A Multi-Agent Crew of AI Scientists That Writes, Checks, and Polishes Your Paper

开源30个专家Agent组成的科研写作系统，逐环节代码校验数字、引用与结论，拦截85处错误。

[阅读原文](https://arxiv.org/abs/2611.39546)

## 内容

arXiv:2611.39546v2 Announce Type: replace
Abstract: Agentic science, in which language-model agents act as AI scientists, can now turn a research repository into a complete paper, but a draft that reads well is not a draft that is right: numbers drift from the data, citations describe a different paper, claims outgrow the experiments, and figures clip their own labels. We present ScientistCrew, an open-source multi-agent system of 30 specialist agents for automated scientific writing, organized the way a lab is. Every hand-off is checked in code before the next agent builds on it: numbers recompute from the raw results, citations are read against the papers they cite, claims are audited against a ledger of what the data supports, and figures and pages are inspected at print size. From a small study and two vision studies it wrote CVPR-format papers in which every number recomputes; its checks stopped 85 errors and flagged every planted miscitation and overclaim. A hand audit of the finished papers found few wrong numbers but claims wider than the study, which ScientistCrew now catches by recording what the study did not test. A writing agent is only as trustworthy as the hand-offs it checks. Project website: https://scientistcrew.github.io/scientistcrew/
