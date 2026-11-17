---
title: "Competent Autonomous Driving Through Fine Tuning Vision Language Action Models with Symbolic Traffic Rules"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20648"
tags: ["VLA", "交通规则", "PyReason"]
---

# Competent Autonomous Driving Through Fine Tuning Vision Language Action Models with Symbolic Traffic Rules

将英国公路代码形式化为可执行逻辑规则作奖励，微调VLA使规则通过率由92.9%升至97.6%。

[阅读原文](https://arxiv.org/abs/2611.20648)

## 内容

arXiv:2611.20648v1 Announce Type: new
Abstract: Vision-language-action (VLA) models offer a unified approach to perception, reasoning, and control for autonomous driving, but accurate action prediction alone does not establish compliance with traffic regulations. This paper presents a rule-guided VLA framework that incorporates symbolic traffic-rule feedback into policy optimisation. The framework combines supervised fine-tuning on expert demonstrations with reinforcement learning (RL) refinement using a reward that encourages encoded-rule compliance while penalising deviations from expert actions. Selected provisions of the United Kingdom Highway Code are formalised as executable first-order logic rules using PyReason, covering speed adaptation, following distance, and road-user priority. A frozen vision-language model extracts scene predicates, which are combined with vehicle-state information to assess the projected consequences of candidate control actions. Offline evaluation on held-out data collected in the CARLA simulator compares three group-based RL methods. The results show improvements in both action prediction accuracy and encoded-rule compliance over the supervised baseline. The best-performing variant increases the overall rule pass rate from 92.9% to 97.6%, with zero observed violations of the encoded road-user-priority check in the evaluated samples. These findings support symbolic rule feedback as a means of improving VLA policy alignment with explicit traffic-rule criteria.
