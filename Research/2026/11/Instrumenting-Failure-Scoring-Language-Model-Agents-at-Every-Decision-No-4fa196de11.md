---
title: "Instrumenting Failure: Scoring Language Model Agents at Every Decision Node in Imperfect-Information Games"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20644"
tags: ["LM Agent评估", "不完全信息博弈", "决策节点评分"]
---

# Instrumenting Failure: Scoring Language Model Agents at Every Decision Node in Imperfect-Information Games

对三个12B-14B模型在五种不完全信息博弈的每个决策节点打分，发现其声明信念与均衡后验存在显著偏差。

[阅读原文](https://arxiv.org/abs/2611.20644)

## 内容

arXiv:2611.20644v1 Announce Type: cross
Abstract: Agent evaluations report task success and rarely say what an agent did at each decision. We score every decision node of three 12B to 14B instruct-tuned language models (LMs) playing five zero-sum imperfect-information games against four opponents on eight properties from decision and game theory, five of them against a CFR+ equilibrium reference. At each node, the LM also states a belief about the opponent's hidden state in a separate call. Without memory and at temperature 0, stated beliefs sit 0.250 to 0.288 in total variation distance from the equilibrium posterior, and where the action responds to the state its agreement with that belief exceeds chance by -0.04 to 0.19. The two calls frame the opponent differently, so the result is a behavioural inconsistency and makes no claim about internal beliefs. Under one prompt and greedy decoding, the LM's action never varies with the state in 10 of the 38 cells where the reference varies its own. Memory lowers the constant-action share in 9 of 13 testable ladders at temperature 0; at temperature 0.2 the cells at 1 fall from 16 to 5 of the 46 informative cells, while the belief results hold. A gate withholds, with a stated reason, any belief score the run cannot support, and seven of the eight non-zero defect rates are attributable to the instrument, a representation, or the LMs.
