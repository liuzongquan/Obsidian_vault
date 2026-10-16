---
title: "Redundant or Necessary? A Benchmark for Detecting Redundant Steps in Agent Trajectories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29893"
tags: ["RedundancyBench", "冗余步骤", "智能体轨迹"]
---

# Redundant or Necessary? A Benchmark for Detecting Redundant Steps in Agent Trajectories

提出冗余步骤检测新问题与RedundancyBench基准，含1920条轨迹与3613条步骤标注，实验显示即使是SOTA模型仍具挑战。

[阅读原文](https://arxiv.org/abs/2605.29893)

## 内容

arXiv:2605.29893v2 Announce Type: replace
Abstract: Computation cost is a critical challenge for LLM agent systems, as their long-horizon trajectories continuously accumulate computational overhead. While existing studies focus on improving the overall efficiency of agent systems, the efficiency of individual steps remains largely unexplored. In this paper, we propose and formulate a new research problem: \textbf{redundant step detection}, aiming to detect these steps that consume substantial computational resources while contributing little or nothing to task completion. To support this initiative, we introduce \textbf{RedundancyBench}, a new benchmark that contains 1,920 trajectories collected from 6 different LLMs with 3,613 step-level annotations. Using RedundancyBench, we develop and evaluate 6 frontier LLMs and Jev as redundant step detectors, summarizing their strengths and limitations. Our experiments reveal that the redundant step detection is still challenging even for SOTA models, such as Claude-Opus-5, particularly without prior information. Code and dataset in this paper are both available in https://anonymous.4open.science/r/RedundancyBench-E0CB.
