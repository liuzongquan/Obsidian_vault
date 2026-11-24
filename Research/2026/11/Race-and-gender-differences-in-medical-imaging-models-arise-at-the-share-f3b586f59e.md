---
title: "Race and gender differences in medical imaging models arise at the shared decision threshold"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.25981"
tags: ["医学影像公平性", "决策阈值", "种族差异"]
---

# Race and gender differences in medical imaging models arise at the shared decision threshold

审计133个医学影像模型，发现群体差异主要出现在共享决策阈值而非排序能力。

[阅读原文](https://arxiv.org/abs/2608.25981)

## 内容

arXiv:2608.25981v3 Announce Type: replace-cross
Abstract: Fairness evaluations compare the performance of a medical imaging model between patient groups. A group difference in how well the model ranks images requires a better model, whereas a difference in error rates at the decision threshold shared by all groups can be addressed at the threshold. In studies of single chest radiograph models, race groups differed in error rates and hardly in ranking. However, to our knowledge, this has not been tested across image encoders, findings, and hospitals. We compared the area under the receiver operating characteristic curve (AUROC), sensitivity, and false positive rate (FPR) between patient groups for 133 classification models from 13 public image encoders. The data comprised more than 700,000 images from 10 different public datasets of chest radiography, dermatology, and funduscopy. The tests resampled patients. Within each of the two hospitals with recorded race, no race difference in AUROC was statistically significant in any of the 117 chest radiograph models. By contrast, the race difference in FPR was significant in 107 models in one hospital, at a median of 12 more false positive calls per 100 radiographs without the finding, and in 54 models in the other, at a median of 6. The same held for 299 models from 22 encoders pretrained in this study with three objectives or race-balanced data and from a randomly initialized encoder. So within a hospital, the race groups differed significantly at the shared decision threshold and not in the ranking, whatever the encoder. Developers and hospitals could examine the decision threshold for each patient group before retraining a model to remove a group difference.
