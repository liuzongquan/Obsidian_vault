---
title: "Transferring Dense Response Contrasts to Distinguish Unseen Perturbations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37414"
tags: ["RELAY", "扰动预测", "基因表达"]
---

# Transferring Dense Response Contrasts to Distinguish Unseen Perturbations

提出RELAY，以训练基因均值锚定并迁移稠密响应对比，在四个细胞系上DE宏F1达0.8941，超过LLM类预测器。

[阅读原文](https://arxiv.org/abs/2611.37414)

## 内容

arXiv:2611.37414v1 Announce Type: cross
Abstract: Predicting how unseen perturbations alter gene expression is essential for prioritizing biological experiments. Through a systematic analysis of single-cell perturbation prediction, we show that post-perturbation expression changes combine each target gene's typical response across perturbations with the perturbation-specific effect on that gene. Capturing only the first component via a training-only gene prior (assigning each target gene its majority training label) already attains a differential-expression (DE) Macro-F1 of 0.8814, surpassing every language-model and expression-based predictor we evaluate. LLM mechanistic reasoning stays near chance within each gene. Prompt ablations show that retrieval LLMs instead rely on outcomes of related training perturbations rather than biological text, yet retrieving a few sparse binary labels ignores dense continuous responses across training pairs and often overrides reliable priors. Meanwhile, our error decomposition shows that direct predictive and generative models misestimate gene means or contrast amplitudes, while learned similarity-based transfer still falls well below the gene prior on DE. We introduce RELAY, a lightweight non-LLM method that anchors on training gene means, transfers dense signed and magnitude contrasts over a biological knowledge kernel, and maps them to calibrated DE and direction-of-change (DIR) decisions. Across the four PerturbQA cell lines, RELAY outperforms every baseline, reaching DE and DIR Macro-F1 of 0.8941 and 0.8722 and improving within-gene balanced accuracy by 4.65 and 4.41 percentage points over the strongest baseline. RELAY also outperforms competing predictors on an unseen cell line and best discriminates unseen chemical compounds while nearly matching the gene prior globally. Code: https://github.com/Cyto-System/Cyto.Perturbation.
