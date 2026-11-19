---
title: "General progress substitutes for specific training data in language models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24844"
tags: ["数据过滤", "能力延迟", "国际象棋"]
---

# General progress substitutes for specific training data in language models

通过在国际象棋、Othello、分子串等任务中屏蔽训练信号，发现通用进展可替代被剔除数据，后续重获能力所需数据随模型变强而减少。

[阅读原文](https://arxiv.org/abs/2611.24844)

## 内容

arXiv:2611.24844v1 Announce Type: cross
Abstract: Language models acquire their capabilities from training data, and developers withhold data during training to keep models from learning capabilities that could be misused. How long this delays a capability, and how much data is needed to acquire it later, is unknown. Here we show that the general progress a model makes on the rest of its training data substitutes for the data that was withheld. We withheld the training signal for individual skills in models of chess, Othello, molecular strings, bracket languages and web text. The delay of a withheld skill in larger models was predicted from smaller ones. A chess model never explicitly trained to respond to check ranked the legal responses almost as well as a model that was. When models were then trained on the withheld data, they acquired the skill with a small fraction of the data needed from initialization, and this fraction decreased as the models progressed. A control rule of equal difficulty was learned much more slowly. A programming language withheld from the training text of a 7-billion-parameter model was regained in the same way. Data filtering therefore delays a capability, and the data required to regain it decreases as models improve.
