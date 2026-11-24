---
title: "Does a Frontier Large Language Model Know What It Can Solve? A 100-Conjecture Calibration Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28827"
tags: ["数学猜想", "校准", "GPT-5.6"]
---

# Does a Frontier Large Language Model Know What It Can Solve? A 100-Conjecture Calibration Study

论文让ChatGPT 5.6 Sol Ultra自行选择100个几何分析开放猜想，模型平均自评成功率0.617，实际仅0.103。

[阅读原文](https://arxiv.org/abs/2611.28827)

## 内容

arXiv:2611.28827v1 Announce Type: new
Abstract: How does confidence correlate with actual performance in large language models, when attacking open research-level math problems? We address this question by studying the performance of ChatGPT 5.6 Sol Ultra on a set of 100 open conjectures in geometric analysis. By construction, the model first selected open problems in geometric analysis that it assessed that it had at least a 50\% chance of proving or disproving, and then assigned a probability of success to each question. 13 questions were then excluded after an audit, and the model was asked to resolve the remaining 87 problems. Its mean stated resolution probability was $0.617$, versus an observed rate of $0.103$ (Brier score $0.351$, ECE $0.513$), thereby demonstrating that the model was systematically over-confident in its self-assessment. However, the scores retained ranking signal (AUROC $0.714$). The model was highly overconfident in probability magnitude but did more often than not assign a high probability of success to the problems that it did resolve, than the problems that it did not. Hence, its probabilities were numerically mis-calibrated but directionally correct. All proofs have been formalized in Lean, thereby verifying correctness, and have been run through a semantic equivalence pipeline to ensure semantic equivalence between the formalized and informal statements. These are exploratory campaign outcomes, not fixed-budget success probabilities. The certificates prove formal statements; for a couple of questions, some geometric inputs are assumed in the lean proofs.
