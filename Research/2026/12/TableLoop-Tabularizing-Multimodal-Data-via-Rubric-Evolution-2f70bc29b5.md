---
title: "TableLoop: Tabularizing Multimodal Data via Rubric Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40072"
tags: ["TableLoop", "评分细则演化", "表格预测"]
---

# TableLoop: Tabularizing Multimodal Data via Rubric Evolution

提出TableLoop用可演化自然语言评分细则把多模态数据转为表格特征，27种配置中26种优于基线。

[阅读原文](https://arxiv.org/abs/2611.40072)

## 内容

arXiv:2611.40072v1 Announce Type: new
Abstract: Many prediction tasks depend on information distributed across text, images, and structured measurements. We introduce TableLoop, a flexible framework that connects language and vision-language models with tabular predictors through learned natural-language rubrics, closing the loop between what a model measures and how useful those measurements are for downstream prediction. A frozen scoring model applies each rubric to produce numeric features, while a tabular predictor's validation performance and errors guide iterative revisions to the rubric's criteria and scoring instructions. The resulting interpretable features are combined with structured measurements for prediction. TableLoop requires no language-model tuning and supports interchangeable scoring models, tabular predictors, and evolution methods. Across nine tasks across clinical risk, persuasion outcomes, essay quality, peer-review, skin-lesion malignancy, and fungal species identity, TableLoop outperforms both structured-data-only prediction and calibrated zero-shot prediction by a larger language or vision-language model in 26 of 27 configurations. TableLoop also outperforms frozen-embedding baselines on 6 of 7 tasks and prompt-optimized direct predictors on all tested tasks. Ablations further demonstrate the value of iterative rubric refinement for downstream tabular prediction. Notably, TableLoop using a smaller open-weight scorer can outperform direct prediction with a frontier model, showing that a smaller model can support stronger predictions when used to extract task-specific features rather than predict the target directly. Beyond prediction, TableLoop produces reusable, interpretable feature tables grounded in real observations, offering a potential source of training and adaptation data for tabular foundation models and an inspectable interface for multimodal-to-table learning.
