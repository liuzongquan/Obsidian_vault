---
title: "RAVO: Reliability-Aware Visual On-Policy Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00724"
tags: ["RAVO", "在线蒸馏", "视觉特权"]
---

# RAVO: Reliability-Aware Visual On-Policy Distillation

RAVO在校验视觉特权教师可靠性的基础上做在线蒸馏，按教师与学生成功率自适应加权指导强度。

[阅读原文](https://arxiv.org/abs/2612.00724)

## 内容

arXiv:2612.00724v1 Announce Type: new
Abstract: Visual on-policy distillation transfers fine-grained perceptual knowledge from a teacher with privileged regional evidence to a student that observes the full image. However, visual privilege does not guarantee effective teacher guidance for every question. The teacher's visual input advantage over the student may not translate into effective distillation guidance, and confidently incorrect predictions can induce strong but misleading updates. Thus we propose RAVO, Reliability-Aware Visual On-Policy Distillation, a framework that strengthens privileged teachers and regulates the transfer of their guidance. RAVO independently verifies positive and negative teacher responses under privileged and corrupted visual inputs, along with student responses under full-image input. Verified rewards reinforce the positive teacher's exploitation of regional evidence, while the three empirical success rates guide reliability-aware gating. Adaptive weighting scales accepted distillation according to positive-teacher success and adjusts student RLVR according to student success. Teacher guidance is transferred through distribution alignment on student-generated prefixes, while student RLVR provides task feedback independently of gate admission. Experiments demonstrate the effectiveness of RAVO, with improved aggregate performance over the visual distillation baselines. Code is available at $\href{https://github.com/waynechu1021/RAVO}{https://github.com/waynechu1021/RAVO}$.
