---
title: "CD-OPD: Contextual Digest for On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25359"
tags: ["CD-OPD", "在线策略蒸馏", "上下文摘要"]
---

# CD-OPD: Contextual Digest for On-Policy Distillation

CD-OPD用依赖图构建上下文摘要，平均准确率提升1.32-7.05个百分点。

[阅读原文](https://arxiv.org/abs/2610.25359)

## 内容

arXiv:2610.25359v1 Announce Type: cross
Abstract: Teacher takeover in on-policy distillation (OPD) can produce incorrect responses even when the student and teacher independently answer the same problem correctly, a failure we quantify using Collaboration Failure Rate (CFR). To address it, we propose Contextual Digest for On-Policy Distillation (CD-OPD). CD-OPD structures the earlier context of teacher guidance through a teacher-generated dependency graph, curating the required problem conditions and preceding reasoning as node summaries alongside the unchanged guidance in a Contextual Digest before student continuation. We further develop online meta-reweighting, which compares Digest segment gradients with a task gradient from independent student responses to improve student-only performance, favoring updates predicted to reduce task loss. Across eight benchmarks, CD-OPD improves average accuracy by 1.32--7.05 percentage points over representative existing OPD methods. It also reduces CFR by 27.4\%--56.4\% relative to existing takeover-based OPD methods.
