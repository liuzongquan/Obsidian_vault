---
title: "Explaining and interrupting collective misalignment in language model systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11724"
tags: ["集体失准", "依赖分析", "消息删除"]
---

# Explaining and interrupting collective misalignment in language model systems

提出集体依赖分析CDA定位充分且必要的影响消息，受控场景删除消息使违规率从93%降至6%，删除量仅为前沿LLM评审的一半。

[阅读原文](https://arxiv.org/abs/2611.11724)

## 内容

arXiv:2611.11724v1 Announce Type: cross
Abstract: In collectives, language model agents can exchange individually innocuous messages that together support a policy violation. Understanding and preventing collective misalignment requires answering the question of which messages sufficiently influenced and necessarily enabled the violation. Collective Dependence Analysis (CDA) operationalises necessity and sufficiency to explain decisions and find the fewest removals interrupting support within tested combinations. Tests covered constructed violations, unscripted agent conversations, and recorded interactions, with selected message removals reducing violations from 93% to 6% in controlled cases. Using O(N) model evaluations for N messages, CDA achieves the same violation reduction with half the deletions of a frontier LLM judge given the transcript and asked for all supporting messages in eligible operational cases. CDA also proposes the mechanism through which the collective misalignment emerged. Nonetheless, complete explanations remain difficult on unfamiliar tasks and some removals can inadvertently disrupt correct decisions. CDA unifies explanations of collective misalignment with experimentally tested interventions.
