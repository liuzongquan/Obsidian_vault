---
title: "ConVAWG: A Retrieval-Grounded Framework for Controlled Synthetic Dialogue Generation in Violence Against Women and Girls"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.11200"
tags: ["ConVAWG", "合成对话", "毒性控制"]
---

# ConVAWG: A Retrieval-Grounded Framework for Controlled Synthetic Dialogue Generation in Violence Against Women and Girls

提出ConVAWG检索接地框架，生成多场景VAWG对话并支持毒性可控与升级检测。

[阅读原文](https://arxiv.org/abs/2608.11200)

## 内容

arXiv:2608.11200v2 Announce Type: replace-cross
Abstract: Conversational data provide valuable insight into the dynamics of Violence Against Women and Girls (VAWG), where abuse may appear in individual messages, emerge across a conversation over time, or surface in exchanges shaped by in-person events. However, privacy and legal constraints limit the availability of large-scale conversational datasets in this domain. Existing research has largely focused on sentence-level toxicity in online communication, leaving a gap in modelling abuse as a relational phenomenon that often unfolds over time. Synthetic dialogue generation offers a promising approach to addressing this gap. We introduce ConVAWG, a retrieval-grounded framework that generates multi-scene VAWG conversations in which abusive behaviour unfolds and escalates across events over time. ConVAWG constructs scenarios from persona seeds sampled to match UK Office for National Statistics victim demographics, grounded in Crown Prosecution Service (CPS) offence definitions and retrieved Domestic Homicide Review cases; converts them into hierarchical event timelines; role-plays them as multi-scene dialogues; and applies activation-steered toxicity control to selected perpetrator utterances. We release over 6,000 multi-turn dialogue events across 200 scenarios with rich scenario-, event-, and turn-level metadata. Human and LLM-as-Judge evaluation show strong dialogue quality and toxicity realism, while ablations and downstream experiments demonstrate controllability and value for abuse and escalation detection.
