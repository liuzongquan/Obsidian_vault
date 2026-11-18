---
title: "When Do Typed Decision Models Work in Transportation? Evidence from Travel Choice and Traffic Signal Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22926"
tags: ["类型化决策模型", "出行选择", "信号控制"]
---

# When Do Typed Decision Models Work in Transportation? Evidence from Travel Choice and Traffic Signal Control

评估类型化决策模型在出行方式选择与信号控制中的表现，发现预测精度不及离散选择模型，但推理时延与计算成本显著更低。

[阅读原文](https://arxiv.org/abs/2611.22926)

## 内容

arXiv:2611.22926v1 Announce Type: cross
Abstract: Typed decision models combine natural-language understanding with a structured interface that returns a selected action and an option-level probability distribution without generating lengthy textual responses. Their low inference cost and response latency make them attractive for transportation problems with predefined alternatives. This paper investigates their effectiveness, robustness, and efficiency in two representative transportation tasks: individual travel-mode choice prediction and sequential traffic signal control. We systematically evaluate TypeSafe Jev and GPT-6 Luna Decisions against conventional transportation methods, reinforcement learning algorithms, and four chat-based large language models. Experiments on the Swissmetro dataset show that typed decision models achieve lower prediction accuracy than traditional discrete choice models and the strongest chat-based baseline, while their performance varies substantially with input representation and question framing. In closed-loop traffic signal control experiments, typed decision models demonstrate competitive performance against established controllers in several scenarios, but exhibit performance degradation under more challenging network conditions. Furthermore, the typed models achieve lower inference latency and computational cost than the evaluated chat-based large language models, highlighting their potential for efficient, zero-shot transportation decision-making. Overall, these findings demonstrate both the potential and limitations of typed decision models, emphasizing the importance of input design, task characteristics, and robustness evaluation for their effective application in transportation systems.
