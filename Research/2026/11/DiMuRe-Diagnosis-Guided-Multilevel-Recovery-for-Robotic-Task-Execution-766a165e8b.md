---
title: "DiMuRe: Diagnosis-Guided Multilevel Recovery for Robotic Task Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04226"
tags: ["DiMuRe", "机器人恢复", "故障诊断"]
---

# DiMuRe: Diagnosis-Guided Multilevel Recovery for Robotic Task Execution

诊断引导的多级恢复框架在受扰机器人任务上把完整成功率从58.68%提升至81.90%，并发布LIBERO-Disturb基准。

[阅读原文](https://arxiv.org/abs/2611.04226)

## 内容

arXiv:2611.04226v1 Announce Type: cross
Abstract: Disturbances can invalidate the conditions required by a robot's next action even when much of its task program remains useful. A recovery system must therefore choose a response suited to the current state. We present DiMuRe (diagnosis-guided multilevel recovery), a framework for robot-use agents that uses phase-specific evidence and method preconditions to select program reuse or predefined recovery skills, including bounded vision-language-action (VLA) grasping. After the original program exits, a multimodal large language model (MLLM) can generate corrective code from images and execution feedback. Local verification checks the outcome of each recovery attempt. We also introduce LIBERO-Disturb, a benchmark for robustness and recovery under mid-execution disturbances, supporting program-based agents and VLA policies. On 801 scheduled disturbed Encore development cases, Local DiMuRe (program reuse and recovery skills) achieves 77.65% complete-task success, compared with 58.68% for the original program under the same physical-step allowance. Full DiMuRe achieves 81.90% with terminal replanning, an additional step allowance, and early handoff. Local DiMuRe also uses fewer physical steps per scheduled episode than the original program.
