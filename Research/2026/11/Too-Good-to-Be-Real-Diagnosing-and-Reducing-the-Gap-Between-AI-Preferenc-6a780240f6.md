---
title: "Too Good to Be Real? Diagnosing and Reducing the Gap Between AI Preference and Real User Engagement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.18282"
tags: ["OMRA", "知乎数据", "参与度对齐"]
---

# Too Good to Be Real? Diagnosing and Reducing the Gap Between AI Preference and Real User Engagement

基于117万条知乎/Quora/Reddit回答发现AI偏好重逻辑而真实互动重情感，OMRA将差距缩小54.4%。

[阅读原文](https://arxiv.org/abs/2609.18282)

## 内容

arXiv:2609.18282v2 Announce Type: replace
Abstract: Large language models are increasingly used to generate and evaluate online content, yet it remains unclear whether the qualities they associate with higher engagement match what real users respond to. We study this question using 1.17 million answers to 25,978 questions from Zhihu, Quora, and Reddit, comparing real platform answers and AI-generated answers across four within-question engagement levels. We introduce Ontological Preference Measurement, which represents answers along three dimensions: logic, affect, and expression. We find a systematic gap between AI preference and real user engagement: as target engagement increases, LLMs add more explicit logical structure, while real user engagement is more strongly associated with affective and expressive salience. We call this tendency logic overbinding. Based on this diagnosis, we propose Ontology-Masked Reasoning Autoencoding (OMRA), a controlled intervention that masks and reconstructs over-explained spans while preserving stance, factual content, and coherence. Across four LLM families, OMRA reduces the measured gap by an average of 54.4%. In human evaluation, OMRA wins 62.4% of pairwise preference judgments against matched real platform answers, even though the real answers are more often judged to be human-written.
