---
title: "Parity Replay: Recovering Unfiltered Rollouts from Filtered LLM Self-Training Logs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00739"
tags: ["RLVR", "幸存者偏差", "Parity回放"]
---

# Parity Replay: Recovering Unfiltered Rollouts from Filtered LLM Self-Training Logs

指出过滤式RLVR日志存在幸存者偏差，提出Parity回放回放半数样本降低偏差。

[阅读原文](https://arxiv.org/abs/2612.00739)

## 内容

arXiv:2612.00739v1 Announce Type: cross
Abstract: Reinforcement learning with verifiable rewards (RLVR) is widely used to improve the reasoning of large language models (LLMs), and popular pipelines keep only rollout groups that contain both correct and incorrect answers. We show that the resulting training logs suffer from survivorship bias. A group for a hard problem survives only because it contains a rare correct answer, so analyses that subsample stored rollouts overestimate how often the model succeeds. On two public math archives, uniformly subsampling eight of sixteen stored responses understates the rate of zero-gradient groups by 5.50 and 10.68 percentage points, and prioritized replay by 16.80 and 27.04. We propose Parity Replay, a training-free rule that returns a random half of a group whenever the discarded half contains an odd number of correct answers. It reduces the error to 0.29 and 0.43 points, and we prove that half a group is the largest fraction any rule can replay as fresh samples. On held-out HumanEval tasks, it cuts the bias of pass@8 under stronger tests from +4.6 and +6.8 points to -0.2.
