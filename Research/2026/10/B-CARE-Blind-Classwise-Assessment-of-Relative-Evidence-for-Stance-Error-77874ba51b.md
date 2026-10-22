---
title: "B-CARE: Blind Classwise Assessment of Relative Evidence for Stance Error Ranking"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29350"
tags: ["B-CARE", "立场检测", "错误排序"]
---

# B-CARE: Blind Classwise Assessment of Relative Evidence for Stance Error Ranking

提出B-CARE不依赖基模型预测，用LLM验证器给候选立场标签打证据分，排序高风险错误。

[阅读原文](https://arxiv.org/abs/2610.29350)

## 内容

arXiv:2610.29350v1 Announce Type: new
Abstract: Stance classifiers make errors that can be costly to identify under limited human-review budgets. Prioritizing potentially incorrect predictions remains challenging, particularly across heterogeneous base models. We introduce B-CARE (Blind Classwise Assessment of Relative Evidence for Stance Error Ranking), a prediction-blind framework for identifying high-risk stance predictions. Given only a target and text, a fixed LLM verifier assigns ordinal evidence scores to all candidate stance labels without observing the base model's prediction or confidence. B-CARE constructs a comparative risk score by contrasting the strongest alternative-class evidence with the evidence supporting the predicted class. The resulting classwise evidence profile can be reused across multiple base models without training a separate error detector or calibrating risk scores. We evaluate B-CARE on four stance benchmarks and three heterogeneous base LLMs, covering 12 dataset-model settings and 5,206 unique test instances. Evaluation includes error-ranking discrimination (AUROC and AUPRC), selective prediction (E-AURC), and review effectiveness (ErrorCapture at fixed review budgets). B-CARE achieves a mean AUROC of 0.735 and a mean AUPRC of 0.524, capturing 41.06% of errors within the highest-risk 20% of predictions. Although B-CARE does not uniformly outperform strong confidence-based baselines, it provides a reusable, complementary evidence signal for prioritizing potentially incorrect stance predictions across heterogeneous models.
