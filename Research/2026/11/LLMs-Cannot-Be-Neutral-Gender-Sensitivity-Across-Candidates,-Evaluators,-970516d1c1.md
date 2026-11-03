---
title: "LLMs Cannot Be Neutral: Gender Sensitivity Across Candidates, Evaluators, and Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02692"
tags: ["性别敏感性", "LLM评审", "决策反转"]
---

# LLMs Cannot Be Neutral: Gender Sensitivity Across Candidates, Evaluators, and Models

30720次评审实验显示显式性别标签使赞成票概率升1.05-1.73点，决策模型较评审模型更稳定。

[阅读原文](https://arxiv.org/abs/2611.02692)

## 内容

arXiv:2611.02692v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used to evaluate candidates for professional roles, raising concerns about their sensitivity to demographic identities. We examine how candidate and evaluator gender assignments affect decisions by LLM-as-a-Judge (LaJ) models and decision language models (DLMs). In a hypothetical city council voting task, eight models evaluated 240 synthetic professional narratives from NVIDIA's US and French Nemotron-Personas datasets under independently varied gender assignments, producing 30,720 judgments. Explicit candidate gender labels increased Yes-vote probability by 1.05-1.73 percentage points relative to unspecified gender, while only the nonbinary evaluator assignment showed a significant increase (1.26 points). Identity matching showed no significant overall association. Yes-vote rates varied across models (81.3-97.2%), and 2.5-3.3% of decisions reversed relative to the unspecified-identity baseline. Under direct substitutions between explicit gender identities, DLMs exhibited fewer decision reversals than LaJ models (1.18% vs. 3.38%), indicating lower observed decision-level gender sensitivity among the tested DLMs. These findings demonstrate that gender sensitivity depends on candidate and evaluator identities and the evaluation model, while highlighting the importance of examining individual decision consistency alongside aggregate differences.
