---
title: "Invisibilization as a Source of Probability Bias in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30785"
tags: ["信任偏差", "贝叶斯决策", "模型审计"]
---

# Invisibilization as a Source of Probability Bias in Language Models

双瓮实验中模型对黑人描述报告者拒评率达46%、白人仅9%，偏差随推理强度上升且由词面而非类别驱动。

[阅读原文](https://arxiv.org/abs/2610.30785)

## 内容

arXiv:2610.30785v1 Announce Type: new
Abstract: Language models are aligned to avoid using protected attributes such as race, ethnicity, and gender to inform their responses. Therefore, they increasingly refuse or hedge when such attributes appear in a prompt. However, if a system must decide how much to learn from what people tell it, it is costly to refuse valuable information because of its source. In this article, we measure the cost of declining information in a two-urn game with an exact Bayesian answer. We present leading LLM models from two developers (OpenAI and Anthropic) with a prompt that requires them to decide how far to trust an unverifiable report from a participant whose description we randomize across ten configurations (6,600 sessions). We show that leading models often decline to assess the reporter, treating information as worthless at rates set by the description rather than by the evidence. At its widest, models decline a Black-described reporter 46% of the time and a white-described reporter 9%; yet, when they do assess the information, the Black-described reporter receives slightly more trust. The bias is invisible to audits that compare average trust or look only at assessed cases. It grows with reasoning effort, follows words rather than categories (models invoke race for "Black" but not for its Spanish translation negro, and never for "Indigenous"), and worsens under warning instructions a practitioner would try first. We also present a scoring option that reduces the refusal rate bias. When a model's trust is scored against revealed truth over repeated rounds, it credits identical records equally. In four of five configurations from Anthropic and OpenAI, the racial gap in trust falls below 0.02 by the last rounds.
