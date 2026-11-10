---
title: "Agent Personas Shift Allocation Decisions About People: What Matters Is Whether the Two Strings Match"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28114"
tags: ["人格偏差", "分配决策", "71.3%"]
---

# Agent Personas Shift Allocation Decisions About People: What Matters Is Whether the Two Strings Match

32.8万次二选一实验显示，人格设定与某候选人记录共享字符串时，指令微调模型71.3%选择该候选人（无共享时50.1%）。

[阅读原文](https://arxiv.org/abs/2605.28114)

## 内容

arXiv:2605.28114v3 Announce Type: replace
Abstract: Language models are increasingly used to make decisions about people, such as whom to interview, which insurance claims to approve and which patients to see first. Research on bias in these decisions has focused on whether a person's race or gender changes the outcome. However, developers also write text that the model reads before every decision, including a persona that gives the model a role and often names a project, team or office. Whether such text affects whom a model selects remains largely unexamined. We asked what happens when a string in the persona also appears in one candidate's record. Across four kinds of decision, fourteen publicly released models and 328,480 choices between two candidates, instruction-tuned models, the kind used in chat assistants, selected the candidate whose record repeated the persona's string in 71.3% of decisions between equally qualified candidates, compared with 50.1% when no string was shared. When that candidate was one step less qualified, the rates were 31.5% and 11.7%. A made-up project code was enough. The effect persisted when the record labelled the string a conflict of interest, even in models that otherwise selected such a candidate less often. When the shared string was the candidate's race, a similar shift appeared. Bias audits built around protected attributes can at most show the resulting gaps between groups, not their source.
