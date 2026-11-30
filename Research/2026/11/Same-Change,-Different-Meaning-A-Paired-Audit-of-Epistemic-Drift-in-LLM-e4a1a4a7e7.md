---
title: "Same Change, Different Meaning: A Paired Audit of Epistemic Drift in LLM Rewrites"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37726"
tags: ["语义审计", "改写漂移", "学术写作"]
---

# Same Change, Different Meaning: A Paired Audit of Epistemic Drift in LLM Rewrites

提出配对语义审计方法，发现散文改写使判定模型误通过率上升23.3-60.0个百分点，加入承诺清单可大幅降低。

[阅读原文](https://arxiv.org/abs/2611.37726)

## 内容

arXiv:2611.37726v1 Announce Type: new
Abstract: Language models are widely used to polish grammar and style in scientific writing, but rewriting can introduce subtle semantic errors. We introduce Semantic Audit, a paired test of meaning-preservation checks, to answer the question: does a judge model give the same verdict on a single semantic edit when the surrounding prose is rewritten? On 80 source topics held out from an earlier study, we plant one change in modality, frequency, or precision and retain its full sentence verbatim in a broader rewrite. Four model endpoints judge the bare edit, the broader rewrite, and the same rewrite with a short commitment checklist. Our audit exposes a gap between preserving a passage's overall message and preserving its commitments. Across four judges, rewriting increased false approval by 23.3 - 60.0 percentage points on complete pairs. The checklist reduced it by 24.0 - 76.0 points. The eight complete-pair tests all had Holm-adjusted p < .001, and the direction of each effect survived every assignment of the 36 missing outcomes. Three contrasts met the prespecified coverage and control criteria.
