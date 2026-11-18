---
title: "FailureGen: Scalable Robot Failure Data Generation with World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22367"
tags: ["FailureGen", "世界模型", "机器人失败数据"]
---

# FailureGen: Scalable Robot Failure Data Generation with World Models

提出FailureGen复用失败轨迹生成带时序事件标注的合成视频，微调Cosmos世界模型做供体运动迁移，失败检测平均精度从0.41提升至0.51。

[阅读原文](https://arxiv.org/abs/2611.22367)

## 内容

arXiv:2611.22367v1 Announce Type: cross
Abstract: Robot failures are difficult to collect at scale, limiting the range of failure scenarios represented in robot learning datasets. We present FailureGen, a method for generating synthetic videos with temporal event annotations by reusing action trajectories from recorded failures. The method comprises four stages: (1) fine-tuning an action-conditioned Cosmos world model on successful and failed real executions; (2) annotating source recordings to identify failure-associated donor segments and compatible successful hosts; (3) transferring donor motion into host contexts, with optional spatial offsets, to generate continuous video rollouts; and (4) annotating and filtering the generated samples according to observed events and visual quality. We study two implementations with different tasks and robot configurations, with visual failure detection serving as one downstream application. In a preliminary comparison, a detector trained on real and generated data achieves an average precision of 0.51, compared with 0.41 using real data alone, and detects 33 of 36 failure intervals, compared with 28 of 36. By reusing observed failures in additional contexts, FailureGen expands the data available for studying robot failures and developing downstream learning methods.
