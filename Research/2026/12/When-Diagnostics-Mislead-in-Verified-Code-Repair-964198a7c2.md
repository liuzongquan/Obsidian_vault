---
title: "When Diagnostics Mislead in Verified Code Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02545"
tags: ["代码修复", "诊断误导", "验证修复"]
---

# When Diagnostics Mislead in Verified Code Repair

隔离实验显示错误诊断会把修复偏好推向只治症状的补丁，独立验证通过率下降。

[阅读原文](https://arxiv.org/abs/2612.02545)

## 内容

arXiv:2612.02545v1 Announce Type: cross
Abstract: An accurate test log can be accompanied by a plausible diagnosis that points to the wrong cause. We isolate the effect of the added diagnosis by holding the program, public log, and verifier fixed. In a follow-up on 80 synthetic cases from 20 distinct source families, a wrong diagnosis shifted preference toward a symptom-only patch (family-weighted root-repair log-odds change -0.600, approximate 95% interval [-1.023,-0.177], 76 scoreable cases). Independently verified free repair fell from one case to zero, with an interval spanning no change. In a six-defect repository development panel, a verbatim-quote screen rejected a useful diagnosis. A graded screen preserved the associated repair, and adding agreement with a second checkpoint reduced forwarded wrong notes from six to three of 12 without changing any verified repair outcome. An executable probe still refuted one high-confidence explanation that passed the agreement check. We describe a prospective repository holdout to estimate the effect of appending generated diagnoses.
