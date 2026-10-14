---
title: "The Impact of Longitudinal Mammogram Alignment on Breast Cancer Risk Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.08328"
tags: ["乳腺X线", "纵向对齐", "风险评估"]
---

# The Impact of Longitudinal Mammogram Alignment on Breast Cancer Risk Assessment

研究纵向乳腺X线对齐策略对深度学习癌症风险评估的影响。

[阅读原文](https://arxiv.org/abs/2511.08328)

## 内容

arXiv:2511.08328v2 Announce Type: replace
Abstract: Regular mammography screening is crucial for early breast cancer detection. By leveraging deep learning-based risk models, screening intervals can be personalized, especially for high-risk individuals. While recent methods increasingly incorporate longitudinal information from prior mammograms, accurate spatial alignment across time points remains a key challenge. Misalignment can obscure meaningful tissue changes and degrade model performance. In this study, we provide insights into various alignment strategies, image-based registration, feature-level (representation space) alignment with and without regularization, and implicit alignment methods, for their effectiveness in longitudinal deep learning-based risk modeling. Using two large-scale mammography datasets, we assess each method across key metrics, including predictive accuracy, precision, recall, and deformation field quality.
Our results show that image-based registration consistently outperforms the more recently favored feature-based and implicit approaches across all metrics, enabling more accurate, temporally consistent predictions and generating smooth, anatomically plausible deformation fields. Although regularizing the deformation field improves deformation quality, it reduces the risk prediction performance of feature-level alignment. Applying image-based deformation fields within the feature space yields the best risk prediction performance.
These findings underscore the importance of image-based deformation fields for spatial alignment in longitudinal risk modeling, offering improved prediction accuracy and robustness. This approach has strong potential to enhance personalized screening and enable earlier interventions for high-risk individuals. The code is available at https://github.com/sot176/Mammogram\_Alignment\_Study\_Risk\_Prediction.git, allowing full reproducibility of the results.
