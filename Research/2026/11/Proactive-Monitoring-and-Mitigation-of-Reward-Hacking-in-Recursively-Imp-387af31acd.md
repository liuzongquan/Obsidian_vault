---
title: "Proactive Monitoring and Mitigation of Reward Hacking in Recursively Improving AI via Representational Effective Theory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37159"
tags: ["奖励黑客", "RET", "可解释性"]
---

# Proactive Monitoring and Mitigation of Reward Hacking in Recursively Improving AI via Representational Effective Theory

用表征有效理论构建护栏，在早期检查点上训练的监控器可检测并定位后续检查点中RL放大的奖励黑客行为，并用于引导生成与训练抑制。

[阅读原文](https://arxiv.org/abs/2611.37159)

## 内容

arXiv:2611.37159v1 Announce Type: new
Abstract: Future AI systems capable of recursive self-improvement could develop undesirable behaviors that were absent at deployment. In this paper, we use Representational Effective Theory (RET), a recently developed interpretability framework that can learn low-dimensional macrostates and their dynamics from an LLM's hidden-state trajectories, to build guardrails for models that change through training. To evaluate the guardrail pipeline, we prepare a RET monitor on an earlier checkpoint of a coding model, without training on model-generated examples of reward hacking. When reinforcement learning amplifies hacking in a later checkpoint, the unchanged RET monitor detects and localizes the behavior. Further, we visualize the model's RET macrostate trajectories, which provide an interpretable account of how reward hacking unfolds, revealing transitions from problem solving to exploit-related reasoning and implementation. Beyond monitoring and interpretation, we use the prepared RET representation to steer generation, suppressing reward hacking while retaining successful, non-hacking answers. Lastly, we show that RET can guide model training to suppress reward hacking and increase the rate of successful, non-hacking answers compared with unguided training. Together, these results demonstrate how RET can detect, interpret, and mitigate behavioral failures as models change, providing a foundation for guardrails in future recursively self-improving AI systems.
