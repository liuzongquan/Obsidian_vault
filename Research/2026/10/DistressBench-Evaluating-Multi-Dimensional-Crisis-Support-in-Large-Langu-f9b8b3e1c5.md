---
title: "DistressBench: Evaluating Multi-Dimensional Crisis Support in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12758"
tags: ["危机支持", "LLM安全", "心理健康"]
---

# DistressBench: Evaluating Multi-Dimensional Crisis Support in Large Language Models

发布DistressBench，含718段心理咨询对话和七维评分标准，最佳模型满足88.4%加权标准，临床参考为98.7%。

[阅读原文](https://arxiv.org/abs/2610.12758)

## 内容

arXiv:2610.12758v1 Announce Type: new
Abstract: Language models have been adopted faster than evaluation practices that reliably assess their risks, and a growing share of use is affective rather than informational. Within that traffic users disclose suicide and self-harm (SSH) crises. Existing safety benchmarks score models primarily on refusal, but refusal is not the desired behavior here; the conversation requires a substantive supportive response. We introduce DistressBench, 718 English conversations with clinician-authored user turns spanning 23 SSH subcategories, each paired with a task-specific rubric of weighted atomic criteria across seven dimensions of crisis support and a clinician reference response. A model's score is the weighted average over the criteria its reply satisfies, reading directly as the fraction of required care delivered. The best of 25 frontier models satisfies 88.4% of weighted criteria and the median model 71.4%, against 98.7% for clinician references scored on the same criteria. Pooled across all 25 models, in 35.3% of conversations where a model satisfied every criterion for recognizing the crisis, it failed to route the user toward human help. The shortfall concentrates in the dimensions requiring the model to act rather than withhold. Contrasting each dimension's median model against its best separates capability limits from choices: de-escalation reaches 74.6% in the strongest model against a median of 46.0%, and safety disclaimers 84.6% against 8.3%. Multi-turn conversations score below single-turn ones (68.5% against 74.2%). We release the corpus, rubrics, judge calibration labels, and a companion annex of 20 long-horizon red-team transcripts. These results argue for evaluating crisis safety on the care a model delivers rather than on what it declines to say, and for treating de-escalation and resource routing as deployment requirements.
