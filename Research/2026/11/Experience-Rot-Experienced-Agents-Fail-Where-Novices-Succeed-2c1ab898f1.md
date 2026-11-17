---
title: "Experience Rot: Experienced Agents Fail Where Novices Succeed"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20922"
tags: ["Experience Rot", "MCP", "Agent记忆"]
---

# Experience Rot: Experienced Agents Fail Where Novices Succeed

论文发现工具静默变更后，有经验Agent多数失败而新手成功，称为Experience Rot，且随经验量增加。

[阅读原文](https://arxiv.org/abs/2611.20922)

## 内容

arXiv:2611.20922v1 Announce Type: new
Abstract: Agents are increasingly built to learn from experience: they keep conversation histories, memory files, retrieved notes and skills, and reuse what worked before. We show that this experience turns against them when their tools change silently. We test a range of models with tools defined as in the Model Context Protocol (MCP). After a silent change, experienced agents fail on most tasks, while agents new to the task mostly succeed. We call this failure Experience Rot. Experienced agents copy their earlier call instead of checking the current interface, even when the tool definition shows the change. Then they report success. When the documentation is incomplete, experience is what makes agents succeed. After a change, the same experience leaves them worse off than no experience at all. The failure appears in every form of memory we test and grows with the amount of experience. Simple remedies fall short: announcing the update barely helps, and pointing the agent to the documentation fails whenever the documentation does not spell out the answer.
