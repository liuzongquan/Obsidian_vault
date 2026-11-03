---
title: "Selection Shapes the Boundary: A Replication of Monotonicity and Label Agreement in Unselected NLI Populations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.19231"
tags: ["NLI", "标注变异", "复现研究"]
---

# Selection Shapes the Boundary: A Replication of Monotonicity and Label Agreement in Unselected NLI Populations

在未筛选的SNLI/MultiNLI上复现单调性与标签一致性分析，发现原边界系选择效应。

[阅读原文](https://arxiv.org/abs/2607.19231)

## 内容

arXiv:2607.19231v2 Announce Type: replace
Abstract: Prior work on human label variation (HLV) in natural language inference (NLI) has often relied on re-annotation resources that select items by disagreement level. An earlier study (Choi, 2026, arXiv:2607.15870) found that hypotheses containing non-upward monotonicity operators showed somewhat higher label entropy in ChaosNLI (Cliff's delta = -0.284), a difference that study reports as sensitive to tagger error. In its SNLI and MultiNLI portions, ChaosNLI re-annotates only items whose majority label carries exactly three of five votes. We replicate this boundary in the unselected populations that ChaosNLI was drawn from. We use the SNLI and MultiNLI development sets with the same operator tagger and a four-level ordinal agreement outcome, under a plan frozen in our working repository before analysis. The planned prediction fails. All seven contrasts return a positive Cliff's delta (non-upward items agree slightly more, not less), the only significant confirmatory contrast has the opposite sign to the planned direction, and every effect is far below our smallest effect size of interest (0.10). Robustness checks support the measurement: simulated tagger misclassification shrinks the effects rather than manufacturing them, and a manual re-tagging audit reaches four-class agreement of 0.875 on a fresh 200-item sample. We conclude that the earlier negative boundary is plausibly a structure conditional on low-agreement selection rather than a population-level property, and that HLV structure claims built on selected re-annotation resources should state their selection conditional explicitly.
