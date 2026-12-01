---
title: "Switchback: A Long-Horizon Agent System for Ultrarunning Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41099"
tags: ["Switchback", "超马训练", "长时程智能体"]
---

# Switchback: A Long-Horizon Agent System for Ultrarunning Training

开源Switchback超马训练智能体系统，174天实测并发布UltraBench，评测得分提升6.2分。

[阅读原文](https://arxiv.org/abs/2611.41099)

## 内容

arXiv:2611.41099v1 Announce Type: new
Abstract: Preparing for an ultratrail race is a months-long experiment in physiological adaptation. Training decisions must account for long-term goals, fitness gains, short-term fatigue, recovery, illness, weather, and physiological data uncertainty, with significant consequences for athlete health. We present Switchback, an open-source agent system that combines a structured constitution, user-owned memory, task-specific skills, an exercise science knowledge base, with tools for accessing wearable data. We deployed Switchback for 174 days while the author-runner prepared for three ultratrail races, covering 102 runs, 1,154 km, 34,554 m of climbing, and 180 elapsed hours, alongside more than 3,100 user and agent messages and 540 million total API tokens. Lessons from this six-month user-agent collaboration shaped UltraBench, a synthetic benchmark of 60 scenarios evaluating training agents for health safety, adaptation, constructive planning, memory stewardship, and tool orchestration. We refined Switchback on 12 development scenarios, and evaluated it on 48 held-out scenarios across six models from three providers. Against baseline CLI agents with identical access to files and tools, Switchback raised the cross-model mean score from 73.4 points to 79.6 points, a paired gain of 6.2 points (+8.4%; 95% CI 4.2-8.2). Even frontier models capable of proficient advice make safer, better-grounded decisions when anchored by structured tool-use, explicit health guardrails, and an exercise science knowledge base. We release Switchback and UltraBench at https://switchback.run as an open testbed for long-horizon human-AI collaboration in endurance sports and athlete health.
