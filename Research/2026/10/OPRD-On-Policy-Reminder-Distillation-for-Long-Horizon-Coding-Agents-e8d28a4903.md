---
title: "OPRD: On-Policy Reminder Distillation for Long-Horizon Coding Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21496"
tags: ["OPRD", "SWE-bench", "编程智能体"]
---

# OPRD: On-Policy Reminder Distillation for Long-Horizon Coding Agents

提出在线策略提醒蒸馏OPRD训练长程编程智能体，在三个SWE-bench基准上平均任务解决率提升11.3个百分点。

[阅读原文](https://arxiv.org/abs/2610.21496)

## 内容

arXiv:2610.21496v2 Announce Type: replace
Abstract: Reliable repository-level coding requires agents not only to generate correct code but also to preserve constraints and respond to tool feedback across long interactions. However, our diagnostic analysis shows that agents often fail to act on relevant information already available in context, while final Pass/Fail outcomes provide only sparse process supervision. We introduce On-Policy Reminder Distillation (OPRD), which combines Multi-Scope Reminder supervision with outcome-based routing on reminder-free student rollouts. Successful rollouts provide autoregressive self-imitation targets, whereas failed rollouts receive Reminder-conditioned reverse-KL supervision from a teacher that re-evaluates the same student-generated prefixes. A Global Reminder converts final-test diagnostics into trajectory-level guidance, while Turn-local Reminders apply only to the next decision following the relevant environment observation. The teacher and student share a two-stage initialization from Coding SFT and Instruction-Following (IF) SFT. At inference, the student operates without Reminders. On SWE-bench Verified, SWE-bench Pro, and SWE-bench Multilingual, OPRD improves the benchmark-averaged task resolution rate by 11.3 points over the open-source Qwen3.5-4B base model. Under the same diagnostic protocol, it reduces the aggregate error-event count from 446 to 222, a 50.2% reduction.
