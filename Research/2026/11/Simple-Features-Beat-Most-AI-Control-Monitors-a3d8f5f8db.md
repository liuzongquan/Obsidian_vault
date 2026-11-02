---
title: "Simple Features Beat Most AI Control Monitors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41713"
tags: ["AI控制", "后门检测", "数据集审计"]
---

# Simple Features Beat Most AI Control Monitors

简单特征在标准数据集上击败24个监控模型中的20个，作者发布重建数据集与有效性检查。

[阅读原文](https://arxiv.org/abs/2610.41713)

## 内容

arXiv:2610.41713v1 Announce Type: cross
Abstract: AI control relies on monitors to catch a capable model that sabotages its work. These monitors are evaluated on their ability to differentiate honest from backdoored code. We show that on a standard evaluation dataset, simple features beat most monitors without ever running the code, outranking 20 of 24 open-weight models prompted as monitors. The dataset gives its labels away in two ways. People wrote the honest solutions and older language models the backdoors, so the style of the code reveals the class. Additionally, problems that LLMs can backdoor have different characteristics, so basic facts about the problem reveal it too. Swapping one class at a time for code by Claude Sonnet 5 shows that these features reward a contrast between authors, since human code against Sonnet 5's backdoors is easier to separate than the original pairs, 0.95 against 0.79. One in seven backdoors in the standard test set fails our validity checks, which distorts comparisons between attackers. A Sonnet 5 monitor appears to catch 77% of the older models' backdoors but 37% of Sonnet 5's, and 78% against 61% once both are verified. We do not show that published monitors rely on these shortcuts, but our findings suggest that a high score on such a dataset is not by itself evidence of sabotage detection. We release the rebuilt dataset and checks.
