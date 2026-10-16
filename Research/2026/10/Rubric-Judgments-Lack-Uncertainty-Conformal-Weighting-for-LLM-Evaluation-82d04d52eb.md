---
title: "Rubric Judgments Lack Uncertainty: Conformal Weighting for LLM Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21214"
tags: ["URW", "rubric评估", "共形校准"]
---

# Rubric Judgments Lack Uncertainty: Conformal Weighting for LLM Evaluation

提出不确定性感知的评分项加权URW，用共形校准量化标准级判断不确定性，提升成对偏好准确率与下游RL对齐。

[阅读原文](https://arxiv.org/abs/2610.21214)

## 内容

arXiv:2610.21214v1 Announce Type: new
Abstract: Rubric-based evaluation is widely used to assess large language model (LLM) outputs by decomposing quality into multiple criteria and assigning each a binary judgment from an LLM verifier. However, judgment certainty varies substantially across criteria. Existing methods uniformly aggregate these judgments into a final score, implicitly treating every criterion as equally certain and overlooking this heterogeneity. As a result, uncertain judgments remain incorporated into reward estimation without distinction, potentially yielding misleading training signals for downstream reinforcement learning (RL). To address this limitation, we propose Uncertainty-aware Rubric Weighting (URW), a training-free framework that quantifies criterion-level judgment uncertainty via conformal calibration. Specifically, URW elicits a soft uncertainty signal from a fixed pool of paraphrased judgment templates and converts it into a per-criterion weight using split-conformal $p$-values with provable coverage guarantees. Extensive experiments demonstrate that URW consistently improves pairwise preference accuracy and delivers stronger downstream RL alignment.
