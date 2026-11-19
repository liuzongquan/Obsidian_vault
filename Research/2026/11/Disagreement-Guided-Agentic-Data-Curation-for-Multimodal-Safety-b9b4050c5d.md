---
title: "Disagreement-Guided Agentic Data Curation for Multimodal Safety"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14256"
tags: ["多模态安全", "数据筛选", "分歧信号"]
---

# Disagreement-Guided Agentic Data Curation for Multimodal Safety

提出以标注分歧为信号的多模态安全数据筛选与检索管线，假负率由0.875降至0.413，检索50例后进一步降至0.245。

[阅读原文](https://arxiv.org/abs/2607.14256)

## 内容

arXiv:2607.14256v2 Announce Type: replace
Abstract: Written safety policies in multimodal settings define categories whose visual boundaries span many contexts. We study disagreement as a signal for identifying useful synthetic boundary cases. Our pipeline generates policy-conditioned images, selects cases with target--rater or inter-rater disagreement, conditionally escalates unresolved cases, and retrieves the resulting rater-labeled examples as in-context demonstrations. On a failure-enriched multimodal safety benchmark, policy grounding reduces false negative rate (FNR) from 0.875 to 0.413 and raises F1 from 0.220 to 0.731; retrieval from 50 disagreement-selected examples further reduces FNR to 0.245, compared with 0.297 from a 350-example Regular pool. The selected memory also improves a different target-model family, with a smaller gain on a proprietary benchmark with a refined policy. In a blinded human study, experts disagree on 24% of disagreement-guided images and 17% of baseline-curated images. These findings support traceable, disagreement-guided curation for multimodal safety evaluation and example selection.
