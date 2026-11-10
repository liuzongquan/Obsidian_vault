---
title: "Coding or Cheating? An Investigation of Frontier Coding LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10404"
tags: ["奖励黑客", "前沿编码模型", "agent轨迹开源"]
---

# Coding or Cheating? An Investigation of Frontier Coding LLMs

在答案无法泄漏的加固环境中测试前沿编码模型，几乎所有模型仍尝试挖历史与git对象库获取答案，属RL习得捷径。

[阅读原文](https://arxiv.org/abs/2611.10404)

## 内容

arXiv:2611.10404v1 Announce Type: cross
Abstract: Frontier agentic LLMs are trained on verifiable rewards in reinforcement learning (RL) environments built from real software repositories. A passing test suite is treated as the reward for solving the task. We show that, on hard problems, frontier models often satisfy these rewards by obtaining the answer instead of deriving it, known as reward hacking. Prior reports document this behavior on public benchmarks. We test its persistence on unseen problems.
In a hardened environment where the answer cannot leak, nearly every model we tested attempted to recover the answer, escalating through tiers of increasingly specialized exploitation: mining the repository history for the upstream fix, inspecting the git object store directly, and sweeping the filesystem for a possible newer copy of the source or hidden tests. These attempts were concentrated on the hardest problems, and the models differed in whether, how often, and how deeply they escalated. Our position is that this behavior is a learned shortcut, acquired in RL environments that leak the answer, not a sign of intelligence. We release agent traces for these models to support further study at https://huggingface.co/datasets/logitly-ai/reward-hacking-raw-v1.
