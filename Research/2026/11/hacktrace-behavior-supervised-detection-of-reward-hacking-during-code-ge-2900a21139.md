---
title: "hacktrace: behavior-supervised detection of reward hacking during code generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.03055"
tags: ["HACKTRACE", "奖励黑客", "代码生成监控"]
---

# hacktrace: behavior-supervised detection of reward hacking during code generation

发布17.3万条标注编码轨迹并训练复用生成内部状态的奖励黑客监控器，每问题平均AUC达0.997、监控开销8毫秒，GRPO惩罚下作弊比例降至1-5%。

[阅读原文](https://arxiv.org/abs/2610.03055)

## 内容

arXiv:2610.03055v2 Announce Type: replace
Abstract: A coding agent can earn a passing grade by fixing its code, or by deleting the test that exposes the bug. Detecting such reward hacking requires recognizing attempted shortcuts, including those that fail. We release 173,561 annotated multi-turn coding trajectories from Qwen3-8B and show that supervising shortcut behavior independently of exploit success substantially improves detection. We introduce HACKTRACE, a behavior-supervised monitor that reads the internal states the agent already computes while generating code. Reusing these states enables monitoring before a turn is complete, without additional language-model tokens or passes. Combining this evidence with static features of the final files achieves a mean per-problem AUC of 0.997 with 8 ms of monitoring overhead, improving both accuracy and latency over monitors that run the model again on an honesty question and answer. The same generation states also provide an inexpensive monitoring signal for reinforcement learning. With strong GRPO penalties, HACKTRACE reduces the cheating share of passing solutions from 82-91% to 1-5%, while retaining honest, correct solutions and maintaining high detection accuracy as the policy evolves. Our results show that both the supervision target and the source of monitoring evidence matter for turning accurate detection into a useful training signal.
