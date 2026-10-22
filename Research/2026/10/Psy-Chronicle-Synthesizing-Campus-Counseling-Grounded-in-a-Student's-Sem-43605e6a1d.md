---
title: "Psy-Chronicle: Synthesizing Campus Counseling Grounded in a Student's Semester Timeline"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.22140"
tags: ["Psy-Chronicle", "心理咨询", "CPCD数据集"]
---

# Psy-Chronicle: Synthesizing Campus Counseling Grounded in a Student's Semester Timeline

提出事件驱动的多轮心理咨询合成框架，发布100名学生、1248次会话的中文校园咨询数据集CPCD。

[阅读原文](https://arxiv.org/abs/2605.22140)

## 内容

arXiv:2605.22140v3 Announce Type: replace
Abstract: Psychological counseling unfolds over many sessions, and what a client brings to each session depends on what has happened in their life since the last one. Existing synthetic counseling corpora are mostly single-session, and multi-session ones advance along a therapy plan without modeling the client's life between sessions. We present Psy-Chronicle, an event-driven framework that grounds multi-session counseling synthesis in a student's semester timeline: each simulated student receives a profile and a semester-long temporal stress event graph, and counseling sessions are generated along this timeline with memory carried across them. Applied to campus counseling, it yields CPCD, an open Chinese dataset of 100 students and 1{,}248 sessions spanning a full semester. The dialogues follow their timelines: dependencies between events carry across sessions, and references to earlier sessions rarely introduce content absent from the trajectory. Under a published evaluation protocol, in basic quality and exceeds all single-session corpora in working alliance. A model fine-tuned on CPCD connects each week's events to earlier ones more often than a model trained on the same data without the dependencies between events, while matching it when the client's situation does not change.
