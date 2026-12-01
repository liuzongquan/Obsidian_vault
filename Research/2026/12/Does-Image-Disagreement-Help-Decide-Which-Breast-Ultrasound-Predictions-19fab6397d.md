---
title: "Does Image Disagreement Help Decide Which Breast Ultrasound Predictions to Defer?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38027"
tags: ["乳腺超声", "误差排序", "置信度"]
---

# Does Image Disagreement Help Decide Which Breast Ultrasound Predictions to Defer?

在1064例乳腺超声病例上检验图像评分分歧对患者级错误排序的增量价值，结论为收益不确定。

[阅读原文](https://arxiv.org/abs/2611.38027)

## 内容

arXiv:2611.38027v1 Announce Type: cross
Abstract: Purpose: We test whether disagreement between two breast ultrasound image scores helps rank patient-level errors after accounting for confidence in the average score.
Methods: We use 1,875 image records from 1,064 BUS-BRA patient groups, including 811 two-image groups. We compare confidence-only and confidence-plus-disagreement error rankers using patient-disjoint nested splits with logistic regression and histogram gradient boosting. Secondary analyses test frozen cutoffs, held-out scanners, and an alternate feature set generated from the public archive.
Results: Adding disagreement changed area under the generalized risk-coverage curve by -0.011 percentage points with logistic regression (paired patient-bootstrap 95% interval [-0.056, 0.033]) and by -0.045 points with gradient boosting ([-0.131, 0.038]). With a confidence-only cutoff set to retain at least 90% of separate calibration patients, the logistic model retained 90.6% of test patients overall, including 83.4% of malignant and 94.1% of benign cases. The benign-minus-malignant coverage gap was 10.7 points (95% interval [6.1, 15.5]).
Conclusion: The incremental benefit of absolute score disagreement was uncertain in this cohort. The frozen cutoff retained fewer malignant cases proportionally, supporting diagnosis-specific reporting alongside overall coverage.
Analysis code and aggregate results are maintained in the private GitHub repository at https://github.com/naazzarov/BUS-BRA-Granular-Computing-Personal/tree/research/patient-deferral/research/patient\_deferral
