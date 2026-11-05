---
title: "Baba in Wonderland: Online Self-Supervised Dynamics Discovery for Executable World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16725"
tags: ["Alice", "可执行世界模型", "Baba Is You"]
---

# Baba in Wonderland: Online Self-Supervised Dynamics Discovery for Executable World Models

提出Alice闭环系统，把失败候选更新作为结构信号，在先验错配环境下学习可执行世界模型。

[阅读原文](https://arxiv.org/abs/2605.16725)

## 内容

arXiv:2605.16725v2 Announce Type: replace
Abstract: Executable world models can be read, edited, executed, and reused for planning, but only if the program captures the environment's transition law rather than semantic shortcuts in its surface vocabulary. We study online executable world-model learning under prior misalignment, where an agent must induce state-dependent dynamics from interaction evidence alone, without rule descriptions, reward signals, or trustworthy lexical priors. We introduce Alice, a closed-loop system that treats failed candidate updates as structural signal: when a candidate explains a new transition but loses previously explained ones, the preservation conflict reveals dynamics that the current program had conflated. Alice refines these conflicts into hypothesis classes that both provide a few broken examples, one per affected class, for update and guide frontier exploration toward transitions that are novel and underrepresented with respect to the current program. We evaluate Alice on Baba in Wonderland, a prior-misaligned variant of Baba Is You that preserves simulator dynamics while replacing semantically meaningful rule-property labels with unrelated words. Experiments show that Alice substantially improves executable world-model learning under prior misalignment, and five-run ablations support overall improvement trends as class structure and exploration signals are added. Project page: https://ssw03270.github.io/BABAinWonderland\_NeurIPS-26\_Page/.
