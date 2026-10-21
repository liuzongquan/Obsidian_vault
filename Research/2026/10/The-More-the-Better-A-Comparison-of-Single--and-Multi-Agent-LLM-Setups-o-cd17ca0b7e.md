---
title: "The More the Better? A Comparison of Single- and Multi-Agent LLM Setups on a Financial Review Task"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27488"
tags: ["单/多智能体对比", "财务复核", "误报率"]
---

# The More the Better? A Comparison of Single- and Multi-Agent LLM Setups on a Financial Review Task

对照实验显示三智能体团队缺陷召回略升但误报增加，平衡准确率变化不超过0.02且耗2.2-2.4倍token。

[阅读原文](https://arxiv.org/abs/2610.27488)

## 内容

arXiv:2610.27488v1 Announce Type: new
Abstract: Practitioner guidance holds that a large language model reviews a document better when the work is divided among agents. We test a narrow form of it in a controlled comparison of single-agent and multi-agent setups on a financial task, reviewing credit assessment memos against requirements. One agent checks six requirements in one call. A team of three on the same model checks the same memo, two requirements each, in the same words, with no roles or later stage. Labels are known for every requirement on 300 synthetic memos, so misses and false alarms are measured separately. Two primary predictions are tested on four models at a Bonferroni-corrected level. Under an instruction to decide each requirement once, the team catches 0.08 to 0.10 more of the defects that carry an explanation on the three models whose single agent misses some, at the corrected level on two. It raises more false alarms on all four, at the corrected level on three. Balanced accuracy, an exploratory measure, changes by 0.02 or less, and the team uses 2.2 to 2.4 times the tokens. Showing each agent the requirements it was not given reduces the added false alarms on the two Claude models, at the corrected level on one. In exploratory comparisons, sampling the single agent three times and flagging on any draw gives higher balanced accuracy than the team on those models, and the team's results depend on the instruction.
