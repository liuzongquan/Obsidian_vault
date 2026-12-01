---
title: "How Retrieved Past Cases Influence LLM Approval Decisions: Recorded Outcomes and Case Facts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00672"
tags: ["检索案例偏差", "标签效应", "审批决策"]
---

# How Retrieved Past Cases Influence LLM Approval Decisions: Recorded Outcomes and Case Facts

审计发现仅把检索案例标签从拒绝改为通过，DeepSeek通过率升39.1个百分点，多款Claude与GPT模型同样受标签影响。

[阅读原文](https://arxiv.org/abs/2611.00672)

## 内容

arXiv:2611.00672v2 Announce Type: replace-cross
Abstract: Decision-support systems built on language models often show the model similar past cases next to the written policy. A past case has two parts: its facts and the decision recorded for it (its label). We propose an audit that measures which part moves the model's decision. The test requests are refund, warranty and claim requests under nine paraphrased public policies, selected as close calls (requests that DeepSeek V4.1 Flash decides both ways). Each is shown with three past cases that are near-copies of it, and we change one part at a time. Changing only the labels from DENY to APPROVE raises DeepSeek's approval rate by 39.1 percentage points. An instruction not to rely on recorded decisions shrinks this label effect without removing it, and when a keyword search picks the cases from a store, flipped stored labels move DeepSeek's decisions toward them. Three Claude and three GPT models decided the same requests. Claude Haiku 5.5, Claude Sonnet 5.5 and GPT-6 Luna also follow the labels; for the largest, Claude Opus 5.5 and GPT-6.1 Sol, no positive label effect was detected, and Sol moved away from the labels with one set of variants. The facts push the other way. With the labels removed, past cases whose facts call for approval lead to fewer approvals than cases whose facts call for denial, by 13 to 41 points in all six Claude and GPT models. Cases shown without a decision should not be assumed neutral for any of the models tested.
