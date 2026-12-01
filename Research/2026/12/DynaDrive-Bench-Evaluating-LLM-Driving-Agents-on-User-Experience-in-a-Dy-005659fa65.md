---
title: "DynaDrive-Bench: Evaluating LLM Driving Agents on User Experience in a Dynamic City"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39889"
tags: ["DynaDrive", "LLM驾驶智能体", "LivingCity"]
---

# DynaDrive-Bench: Evaluating LLM Driving Agents on User Experience in a Dynamic City

在LivingCity模拟器上评估LLM驾驶智能体全天用户体验，发现高完成率掩盖体验不佳。

[阅读原文](https://arxiv.org/abs/2611.39889)

## 内容

arXiv:2611.39889v1 Announce Type: cross
Abstract: LLM driving agents manage a user's driving day: when to leave, how to route, where to park or charge, and how to adapt. Existing benchmarks judge them like navigators, checking static plans or trip-by-trip completion. Yet users care how the whole day goes as the city changes. We introduce DynaDrive-Bench on LivingCity, a data-calibrated, minute-level simulator over real urban road networks. Traffic, crashes, parking and charger queues, energy, and user requests evolve independently and respond to the agent under driver-level partial observability. Each stressed bilingual day is scored directly from execution, with no LLM judge. Completion is only the floor; the score prices time, lateness, and money against a same-day full-information reference. Evaluating eight LLM agents shows that static plans break down in execution, while high completion masks poor user experience. Agents finish errands but waste user time, reroute unproductively, and most often fail on tomorrow's energy. Guided by these findings, we propose SimAct, a simulate-before-acting baseline that consistently improves performance. Together, LivingCity, DynaDrive-Bench, and SimAct offer a reproducible testbed and direction for user-centered driving agents in changing cities.
