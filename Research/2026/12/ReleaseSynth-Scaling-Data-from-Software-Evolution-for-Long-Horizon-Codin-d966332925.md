---
title: "ReleaseSynth: Scaling Data from Software Evolution for Long-Horizon Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01824"
tags: ["ReleaseSynth", "编码智能体训练", "版本演进数据"]
---

# ReleaseSynth: Scaling Data from Software Evolution for Long-Horizon Coding Agents

提出从软件版本演进合成训练任务的ReleaseSynth，构造4.5万任务，Qwen3.6-27B在DeepSWE上提升20个百分点。

[阅读原文](https://arxiv.org/abs/2612.01824)

## 内容

arXiv:2612.01824v1 Announce Type: cross
Abstract: As coding-agent evaluation expands from issue resolution to long-horizon software development, existing training tasks mostly focus on single pull requests or small units of code. Software releases capture development at a coarser grain and highlight core features, but a whole version transition is too large to serve as a training task. We introduce ReleaseSynth, a pipeline that decomposes version transitions into individual changes, extracts the feature seeds, and synthesizes them into executable training tasks. From 8,604 transitions in 6,062 repositories, we use ReleaseSynth to construct 45,262 tasks whose reference solutions have a median of 400 changed lines across 7 files. Using DeepSeek-V4.1-Flash-1017 with Claude Code as a teacher, we successfully roll out 19,461 of these tasks. Fine-tuning Qwen3.6-27B, Qwen3.6-35B-A3B, and Qwen3.8-27B on them improves all three on DeepSWE v1.1, with Qwen3.6-27B rising from 13.3% to 33.3% (+20.0 pp). Training on feature implementation also improves Qwen3.6-27B on SWE-Bench Pro v2 (+12.1 pp), Terminal-Bench 2.1 (+12.6 pp), and NL2Repo-Bench (+10.5 pp), surpassing base Qwen3.8-27B. Code is available at https://github.com/DonaldLamNL/ReleaseSynth
