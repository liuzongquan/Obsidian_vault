---
title: "HealthOpsBench: Administrative Work in Outpatient Neurology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06078"
tags: ["HealthOpsBench", "医疗行政", "Agent基准"]
---

# HealthOpsBench: Administrative Work in Outpatient Neurology

构建40项美国门诊神经科行政任务基准，最佳模型Gemini 4 Neon完成率46.7%，无模型全面领先。

[阅读原文](https://arxiv.org/abs/2612.06078)

## 内容

arXiv:2612.06078v1 Announce Type: new
Abstract: Agent benchmarks in healthcare have focused largely on clinical work, yet much of what lets a practice treat and bill its patients is administrative. We introduce HealthOpsBench, 40 administrative tasks from US outpatient neurology built from de-identified records of real practices: 6 prior authorizations by fax, 13 by payer portal, 12 claim decisions and 9 referral intakes. To finish a task, an agent must find and reconcile evidence across visit notes, administrative notes, scanned documents and billing history, then deliver the output the next person needs, such as a payer form ready for submission or a justified decision to file or hold a claim. Agents work through a file system, a FHIR-compatible server, and a simulated EHR and payer portal that they operate by computer use. Six frontier models each made three attempts on every task. Gemini 4 Neon had the highest combined completion rate (46.7%), followed by Claude Opus 5.5 (42.1%), but no model led everywhere: Neon was strongest at finding the evidence that matters, Opus at resolving conflicting records and GPT-6.2 Astra on the tasks that require computer use. In an ablation that replaces the EHR screens with API access to the same charts, the models weakest at computer use improved the most, but other failures remained and the best completion rate on these tasks reached 56%.
