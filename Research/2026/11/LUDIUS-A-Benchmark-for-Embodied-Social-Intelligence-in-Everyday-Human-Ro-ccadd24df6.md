---
title: "LUDIUS: A Benchmark for Embodied Social Intelligence in Everyday Human-Robot Interactions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34328"
tags: ["LUDIUS", "社交智能基准", "具身机器人"]
---

# LUDIUS: A Benchmark for Embodied Social Intelligence in Everyday Human-Robot Interactions

提出围绕15项社交智能技能的机器人社交智能基准LUDIUS，含六个模拟周版本，发现模型在推断他人所见与兼顾安全规范时表现明显下降。

[阅读原文](https://arxiv.org/abs/2611.34328)

## 内容

arXiv:2611.34328v2 Announce Type: replace-cross
Abstract: Social intelligence in a robot requires interpreting a situation from the perspectives of the people involved and using that understanding to decide when and how to act. We introduce LUDIUS, a benchmark for evaluating how vision-language models exercise this judgment through a robot's verbal responses and actions, organized around 15 social intelligence skills drawn from social psychology, sociology, and cognitive science. LUDIUS comprises six editions, each a collection of episodes spanning one simulated week. Three editions each cover all 15 skills in a different household. The other three focus on interactions involving multiple people, safety, and context-specific norms, respectively. We evaluate frontier models and a smaller model finetuned on social-interaction data we generated, using a common evaluation harness. The harness supplies each model with the robot's camera views and residents' reactions, retrieves relevant interaction history, and converts the model's tool calls into robot verbal responses and actions. Models tend to perform worse when they must reason about what a resident saw or heard earlier, reconcile competing interests, or fulfill a request within safety constraints and household rules. Beyond the home setting, LUDIUS's design pipeline offers a way to construct social intelligence benchmarks by translating social intelligence skills into context-specific judgments and observable robot behavior. The benchmark will be available at https://github.com/ludo-robotics-ai/ludius-bench.
