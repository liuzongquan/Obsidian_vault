---
title: "Not All Evidence Is Equal: Source-Sensitive Calibration in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02065"
tags: ["来源可信度校准", "土耳其语", "LLM校准"]
---

# Not All Evidence Is Equal: Source-Sensitive Calibration in Large Language Models

在土耳其语与英语中对比人类与LLM对信息源可信度的校准，发现模型仅部分利用来源线索。

[阅读原文](https://arxiv.org/abs/2612.02065)

## 内容

arXiv:2612.02065v1 Announce Type: cross
Abstract: Large language models are increasingly used in settings where information must be evaluated not only for content, but also for reliability. This paper introduces a human-grounded evaluation of source-sensitive calibration in Turkish and English.\footnote{All data and code are available at: https://github.com/ysufsimsek/Not-All-Evidence-Is-Equal-Source-Sensitive-Calibration-in-Large-Language-Models/tree/main} Across hearer-side uptake tasks, we manipulate source reliability while holding propositional content constant, and test whether humans and LLMs adjust action-readiness judgments according to source trustworthiness. Turkish human participants show robust source sensitivity: they are substantially more willing to act on information attributed to high-trust sources than to low-trust sources, while Turkish evidential morphology itself does not independently affect uptake once the source is overtly specified. LLMs show weaker calibration. In Turkish, models partially register explicit source reliability, but the effect is much smaller than in humans and there is no reliable effect of the \textit{-DI}/\textit{-mI\c{s}} contrast. In English, models show small effects of both source reliability and the lexical marker \emph{apparently}, but no robust interaction between them. These results suggest that current LLMs encode source cues only partially and often fail to convert them into human-like judgments about when information is reliable enough to guide action.
