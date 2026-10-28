---
title: "Which Hand Was Late? Diagnosis for Robot Failure Recovery in Bimanual Tool Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37533"
tags: ["双臂工具使用", "故障诊断", "VLM"]
---

# Which Hand Was Late? Diagnosis for Robot Failure Recovery in Bimanual Tool Use

研究双臂工具使用中的失败诊断，测量各传感通道可识别哪些失败原因，并验证升级式修复策略的效果。

[阅读原文](https://arxiv.org/abs/2610.37533)

## 内容

arXiv:2610.37533v1 Announce Type: cross
Abstract: Failure diagnosers for robot manipulation are increasingly vision--language models (VLMs), trained and evaluated on single-arm failures produced by perturbing a successful demonstration. Bimanual tool use adds failures of other kinds: a tool that slips out of its socket while still held, two correct gestures made at different times, and attempts that fail for two reasons at once. On a simulated bimanual tool-use task whose failure causes are read from the recorded trace, we measure what each sensing channel lets a diagnoser tell. The tool's slip is read on the tool hand; which hand was late is read on both arms, while a sensor on one hand reads its own hand's delay and at most part of the other's; and whether a late attempt was also pushed too weakly is not identifiable from passive sensing when the tool hand is late. Within two attempts, a repair policy that escalates when the cause is not identifiable repairs as many failures as one told the true cause. A VLM's internal state carries the late hand almost perfectly, along a direction no closer to the one its answer reads than a random one; whether the answer reports it depends on the wording of the question.
