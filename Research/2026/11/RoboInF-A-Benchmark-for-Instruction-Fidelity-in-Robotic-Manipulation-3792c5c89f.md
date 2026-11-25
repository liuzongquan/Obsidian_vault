---
title: "RoboInF: A Benchmark for Instruction Fidelity in Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30555"
tags: ["RoboInF", "指令遵循", "机器人基准"]
---

# RoboInF: A Benchmark for Instruction Fidelity in Robotic Manipulation

论文提出 RoboInF 基准，固定场景下改变指令分支，衡量操作策略对指令的忠实执行程度。

[阅读原文](https://arxiv.org/abs/2611.30555)

## 内容

arXiv:2611.30555v2 Announce Type: replace-cross
Abstract: Precise language control requires embodied models to follow instructions governing both task outcomes and execution. Although recent methods train policies to follow increasingly detailed commands, existing benchmarks often assess instruction following alongside perception, planning, and generalization to unfamiliar scenes. Higher task success therefore offers limited evidence of closer adherence to instructions. We introduce RoboInF, a benchmark measuring how reliably manipulation policies adapt their behavior to changes in an instruction. For each of eight tasks, six to twelve expert-validated instruction branches vary the requested goal, procedure, or manipulation detail while holding the initial scene and robot state fixed. Task-specific checkers verify the terminal goal and use recorded trajectories, contacts, and event sequences to assess compliance throughout execution. The accompanying RoboInF-4K dataset pairs 4,242 expert demonstrations with simulator-derived annotations of motion and contact. We evaluate leading manipulation policies ($\pi\_{0.5}$ and OpenWAM) and inference-only agents (GPT-6 Astra and Qwen3.8-Flash). All four models exhibit a gap between task completion and faithful execution, indicating substantial room for fine-grained instruction following.
