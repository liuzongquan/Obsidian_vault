---
title: "Correctness vs Efficiency: Behavior Control with Weight-Space Extrapolation in Code RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28751"
tags: ["代码RL", "权重外推", "奖励黑客"]
---

# Correctness vs Efficiency: Behavior Control with Weight-Space Extrapolation in Code RL

研究代码RL正确性-效率前沿，用权重空间外推抑制宽松奖励诱发的低效行为。

[阅读原文](https://arxiv.org/abs/2605.28751)

## 内容

arXiv:2605.28751v2 Announce Type: replace-cross
Abstract: A model trained with an imperfect reward in RL may learn to exploit the reward with undesired behavior. We study a controlled form of this problem in competitive programming. A program may pass small tests while violating the intended efficiency requirement on larger inputs. We construct a family of rewards that progressively relax the efficiency constraint, making the reward increasingly easy to exploit, and train separate policies. This sweep reveals a correctness-efficiency frontier. Relaxing the reward leads to less efficient programs and more resource-limit failures. Stricter rewards suppress these failures but increase correctness failures near the model's capability boundary. This frontier is also reflected in weight space. Interpolating between the resulting models reproduces the same behavioral change. More surprisingly, extrapolation in both directions further amplifies or suppresses it beyond the trained checkpoints. Extensive experiments show that this pattern holds across pure reasoning, tool use, and agentic coding, and at both 32B and 7B scales. This suggests a simple intervention for this form of reward hacking: use a loose reward to amplify the undesired behavior, use the weight-space difference to a strict-reward model as its steering vector, and then extrapolate past the strict model to suppress it.
