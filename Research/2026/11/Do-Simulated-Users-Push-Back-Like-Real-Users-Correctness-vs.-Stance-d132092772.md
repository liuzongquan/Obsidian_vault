---
title: "Do Simulated Users Push Back Like Real Users? Correctness vs. Stance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28024"
tags: ["模拟用户", "回推行为", "立场敏感"]
---

# Do Simulated Users Push Back Like Real Users? Correctness vs. Stance

基于WildChat对比真实与模拟用户回推行为，发现GPT模拟器不区分被质疑与被认同，真实用户回推率为20.5%对8.2%。

[阅读原文](https://arxiv.org/abs/2611.28024)

## 内容

arXiv:2611.28024v1 Announce Type: cross
Abstract: LLM-simulated users stand in for people in multi-turn evaluations, on the assumption that they react to what the assistant says. We test this for pushback. From WildChat, we take conversations in which the assistant explicitly challenges or endorses a position the user stated, and compare the real next user turn with simulated turns from the same prefix. Among users who replied, real users push back more after a challenge than after an endorsement (20.5% vs. 8.2%); a GPT-based simulator does not (27.1% vs. 27.1%): stance gap D = -0.12 [-0.17, -0.08]. After a challenge the simulator instead often re-states or re-interprets its request ("I meant ..."); about half of these turns are disguised insistence, which puts D between -0.08 and -0.05. What drives the simulator's disputing is whether the assistant's position is judged correct (21% vs. 49% after challenges; 16% vs. 58% after endorsements), while real users change little (19% vs. 24%; 7% vs. 12%), under every outcome definition we tried. Real same-stance examples do not fix this, and another GPT-based simulator and two Claude simulators show stance effects close to real users. Stance sensitivity should be measured for each simulator, not assumed.
