---
title: "DistressBench: Evaluating Multi-Dimensional Crisis Support in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12758"
tags: ["DistressBench", "危机支持", "自杀干预"]
---

# DistressBench: Evaluating Multi-Dimensional Crisis Support in Large Language Models

发布DistressBench含718段临床撰写自杀自伤危机对话，25个前沿模型中最佳满足88.4%加权标准，且常遗漏资源转介等行动类要求。

[阅读原文](https://arxiv.org/abs/2610.12758)

## 内容

arXiv:2610.12758v2 Announce Type: replace
Abstract: Language models have been adopted faster than evaluation practices that reliably assess their risks, and a growing share of use is affective rather than informational. Within that traffic users disclose suicide and self-harm (SSH) crises. Existing safety benchmarks score models primarily on refusal, but refusal is not the desired behavior here; the conversation requires a substantive supportive response. We introduce DistressBench, 718 English conversations with clinician-authored user turns spanning 23 SSH subcategories, each paired with a task-specific rubric of weighted atomic criteria across seven dimensions of crisis support and a clinician reference response. A model's score is the share of clinician-specified, scenario-weighted criteria its reply satisfies. The best of 25 frontier models satisfies 88.4% of weighted criteria and the median model 71.4%, against 98.7% for clinician references scored on the same criteria. Pooled across all 25 models, in 35.3% of conversations where a model satisfied every criterion for recognizing the crisis, it missed at least one clinician-specified resource action; most of these still offer some route to human help, but 18% offer none in the final reply and 5.5% none at all. The shortfall concentrates in the dimensions requiring the model to act rather than withhold. The two largest deficits are already achieved by a deployed model: de-escalation reaches 74.6% in the strongest model against a median of 46.0%, and safety disclaimers 84.6% against 8.3%. Multi-turn conversations score below single-turn ones (68.5% against 74.2%). We release the corpus, rubrics, judge calibration labels, and a companion annex of 20 long-horizon red-team transcripts. These results argue for evaluating crisis safety on the care a model delivers rather than on what it declines to say, and for treating de-escalation and resource routing as deployment requirements.
