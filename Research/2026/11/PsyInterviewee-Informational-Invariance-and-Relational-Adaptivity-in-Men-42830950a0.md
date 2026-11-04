---
title: "PsyInterviewee: Informational Invariance and Relational Adaptivity in Mental Health Interview Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41289"
tags: ["PsyInterviewee", "心理健康访谈", "信息不变性"]
---

# PsyInterviewee: Informational Invariance and Relational Adaptivity in Mental Health Interview Simulation

论文提出 PsyInterviewee，分离受保护事实通道与互动通道以提升心理健康访谈模拟的可靠性。

[阅读原文](https://arxiv.org/abs/2610.41289)

## 内容

arXiv:2610.41289v2 Announce Type: replace
Abstract: LLM-based simulated interviewees support interviewer training and the evaluation of mental health interviewing systems. Existing studies have primarily focused on improving human-likeness through richer patient profiles and behavioral modeling. However, human-likeness alone does not establish their reliability. Reliable simulation requires preserving profile-grounded clinical facts (informational invariance) while adapting disclosure and interaction behavior to the interview (relational adaptivity). To this end, we introduce PsyInterviewee, which separates a protected truth channel from a dynamic interaction channel and verifies generated clinical claims against the profile. Specifically, asymmetric write permissions allow dialogue context to update disclosure and behavioral states without authorizing new clinical facts; these states guide what profile-supported information is revealed and how it is expressed. In an automated evaluation of interactions between LLM-based interviewers and interviewees, PsyInterviewee achieves higher scores than four representative baselines on most metrics across both axes, as assessed by two LLM judges. Ablations suggest that the two channels contribute to clinical grounding and response modulation, respectively.
