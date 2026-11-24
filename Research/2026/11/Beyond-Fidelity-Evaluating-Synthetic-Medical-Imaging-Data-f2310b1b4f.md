---
title: "Beyond Fidelity: Evaluating Synthetic Medical Imaging Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28154"
tags: ["ScoreCard", "合成医学影像", "数据评估"]
---

# Beyond Fidelity: Evaluating Synthetic Medical Imaging Data

提出ScoreCard工具包，从一致性、覆盖度、完整性等维度评估合成医学影像数据集质量。

[阅读原文](https://arxiv.org/abs/2611.28154)

## 内容

arXiv:2611.28154v1 Announce Type: cross
Abstract: The growing use of synthetic medical imaging datasets (SMD) in the development and evaluation of machine learning models has motivated interest in systematic methods to assess dataset quality across different imaging modalities. Common evaluation strategies rely heavily on fidelity-oriented metrics developed for general computer vision and may not capture clinically relevant properties such as anatomical plausibility, dataset coverage, metadata completeness, subgroup consistency, or documentation quality. We present the ScoreCard Toolkit that operationalizes six of the seven dimensions found within the 7Cs approach for SMD evaluation across Congruence, Coverage, Completeness, Consistency, Constraint, and Comprehension. The ScoreCard Toolkit provides a modular pipeline for preprocessing, feature extraction, metric computation, visualization, and structured scorecard generation. This approach complements standard fidelity-based evaluation by exposing quality characteristics not captured by those measures alone, including constraint violations, anatomically implausible shape artifacts, and metadata-related consistency issues. The toolkit supports appearance, texture, and shape features and is designed to accommodate additional feature representations, including radiomic features, deep-learning embeddings, and foundation-model representations. We demonstrate the end-to-end workflow across three imaging modalities: synthetic digital pathology whole-slide image patch data, synthetic digital mammography, and synthetic head CT. Across all three modalities, the resulting scorecards reveal dataset-specific quality characteristics, such as distributional biases and coverage gaps that may impact their effectiveness for model development or testing. ScoreCard provides a practical, extensible, and modality-agnostic approach for evaluating and transparently reporting SMD quality.
