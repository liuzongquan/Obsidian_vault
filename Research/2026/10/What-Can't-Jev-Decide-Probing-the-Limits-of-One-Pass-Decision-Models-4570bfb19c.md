---
title: "What Can't Jev Decide? Probing the Limits of One-Pass Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24929"
tags: ["Jev", "单次前向决策", "多步更新"]
---

# What Can't Jev Decide? Probing the Limits of One-Pass Decision Models

探测单次前向决策模型Jev极限，20k token内无错，但状态多次更新后准确率降至53-80%，且无法识别陈旧输入错误。

[阅读原文](https://arxiv.org/abs/2610.24929)

## 内容

arXiv:2610.24929v1 Announce Type: cross
Abstract: Jev and its open replicas choose among the options a caller supplies with a single forward pass, fast enough to decide inside an agent loop. We ask what such a model cannot decide, and find a simple limit: Jev cannot make a decision that an LLM makes only by writing out intermediate steps. On a benchmark that varies one factor at a time, Jev finds and selects records without error up to 20k tokens and 64 options, but once the answer depends on two or more updates of one user, accuracy falls, to 53-80% at sixteen updates, because similar records interfere. Given a stale summary of the state, Jev follows it. On real decision items graded by how many thinking tokens a reference LLM needs, Jev answers 97.5% of the items that one forward pass of that LLM solves, but only 74% of the others. Jev also does not know its limit: its confidence flags the errors it makes itself but not those it inherits from a stale input, and neither an explicit nor a trained hand-off option catches the latter. The open models we evaluate share these limits. Checking the state such models rely on requires a model that reasons.
