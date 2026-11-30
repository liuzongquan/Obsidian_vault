---
title: "A Study of Reinforcement Learning Reward for Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17174"
tags: ["代码生成", "奖励函数", "强化学习"]
---

# A Study of Reinforcement Learning Reward for Code Generation

比较五种代码生成RL奖励，发现静态检查奖励可替代执行奖励并将训练时间最多减半。

[阅读原文](https://arxiv.org/abs/2605.17174)

## 内容

arXiv:2605.17174v2 Announce Type: replace-cross
Abstract: Reinforcement learning (RL) is widely used to improve code generation, typically with rewards based on execution-based test outcomes, but such rewards can be slow, sparse, and misleading, destabilizing training. Execution-free rewards, such as parser- or similarity-based rewards, have been proposed, yet it remains unclear how their effectiveness varies across different model architectures, particularly as diffusion language models emerge as an alternative to autoregressive (AR) models. We present a comprehensive study comparing five reward functions, applied individually, in combination, and via progressive scheduling, across two AR models and two diffusion models, evaluated on HumanEval(+), MBPP(+), and LiveCodeBench. In the single-reward setting, the static checking reward is a strong alternative to the execution-based reward, improving performance in three of four models and reducing wall-clock training time by up to 50% for some AR models. These findings suggest that developers should also consider lightweight yet effective alternatives to expensive execution-based rewards in RL.
