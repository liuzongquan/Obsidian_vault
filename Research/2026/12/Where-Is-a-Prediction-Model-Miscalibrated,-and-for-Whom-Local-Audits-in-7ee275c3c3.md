---
title: "Where Is a Prediction Model Miscalibrated, and for Whom? Local Audits in Outcome-Learned Pockets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02639"
tags: ["局部校准审计", "公平性", "置信区间"]
---

# Where Is a Prediction Model Miscalibrated, and for Whom? Local Audits in Outcome-Learned Pockets

提出基于随机森林相似度的局部校准审计，在17个仿真场景中15个更好地定位单一群体植入误差，并用于Obermeyer等公开数据。

[阅读原文](https://arxiv.org/abs/2611.02639)

## 内容

arXiv:2611.02639v2 Announce Type: replace-cross
Abstract: Overall and group-level averages, and ranking metrics such as the AUC, can hide sets of observations for which a prediction model systematically over- or under-predicts. We present an audit that asks where a model is miscalibrated (in which sets of similar observations it over- or under-predicts on average) and for whom (whether its average prediction error differs between demographic groups, such as by race or sex, within the same set). It groups observations into pockets using random-forest similarity, which in effect weighs each feature by its importance for predicting the outcome, with a ridge-regression grouping alongside. Pockets are learned on one sample and tested on another, with simultaneous confidence intervals that allow for correlation within units such as hospitals; the audit works from features, outcomes and fixed predictions, not model internals. In 17 simulation scenarios with an error planted for one group, the combined audit located it better than the strongest alternative grouping in 15, with false-alarm rates near or below 5%; with a local error planted for everyone, it won in 12 of 15 scenarios at the smaller error size and lost when the error was unrelated to the outcome. In public synthetic data from the care-management algorithm studied by Obermeyer et al., it found no detectable overall error but under-prediction of illness in the sickest pockets and over-prediction elsewhere, and distinguished Black patients' concentration where the score under-predicted for everyone from a Black-White gap within pockets. For APACHE IVa, an exploratory analysis located its previously reported over-prediction of hospital mortality for ICU stays in a low-risk pocket holding half of the audit stays, and less firmly in a mostly ventilated pocket; none was detected in a moderate-risk one. Two chest X-ray classifiers showed offsetting local errors behind no detectable overall error.
