---
title: "SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38588"
tags: ["SIRCA", "根因归因", "Agent轨迹"]
---

# SIRCA: Root Cause Attribution in LLM Agent Trajectories via Static Interventions

提出SIRCA利用用户反馈和静态干预定位LLM Agent轨迹根因，在Who&When上提升36.59%。

[阅读原文](https://arxiv.org/abs/2611.38588)

## 内容

arXiv:2611.38588v1 Announce Type: new
Abstract: Identifying the root causes of failures in large language model (LLM) agents is difficult because errors may propagate across multiple trajectory steps, thereby obscuring their true origins. User feedback can often point to specific problems in agent behavior, providing direct evidence for tracing error origins. To this end, we propose Static Intervention for Root Cause Attribution (SIRCA), a method that leverages user feedback to localize root causes in agent trajectories without replaying agent execution. SIRCA uses negative user feedback as an attribution anchor, constructing an attribution graph to model error origins and their propagation processes. For trajectories without negative user feedback, it instead constructs alternative anchors from task failure information. SIRCA then determines the final root causes through LLM-based evaluation of static intervention repair proposals. On the Algorithm Generated (AG) and Hand Crafted (HC) datasets of Who&When, SIRCA achieves relative improvements of 36.59% and 13.51%, respectively, in root cause localization accuracy over the strongest baseline on each dataset. On the multi root cause wireless agent dataset with user feedback, SIRCA improves trajectory averaged F1 and recall by 9.58% and 32.52%, respectively, relative to the strongest baseline. In addition, we release the wireless agent dataset and the SIRCA source code to support future research.
