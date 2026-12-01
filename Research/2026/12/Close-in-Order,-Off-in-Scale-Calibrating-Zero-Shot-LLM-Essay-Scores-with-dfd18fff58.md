---
title: "Close in Order, Off in Scale: Calibrating Zero-Shot LLM Essay Scores with Human Ratings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39949"
tags: ["作文自动评分", "QWK", "后校准"]
---

# Close in Order, Off in Scale: Calibrating Zero-Shot LLM Essay Scores with Human Ratings

用18个开源与4个闭源模型评1000篇作文，无一开源模型达QWK 0.70，瓶颈在分数校准。

[阅读原文](https://arxiv.org/abs/2611.39949)

## 内容

arXiv:2611.39949v1 Announce Type: cross
Abstract: Large language models (LLMs) are used in increasing amounts for automated essay scoring (AES), yet evaluations typically test few proprietary models, rarely report token usage or cost, and summarize agreement with a single coefficient. We score 1,000 essays from ASAP 2.0 with 18 open-weight LLMs (21B-1.6T parameters) and 4 proprietary models using one role-based rubric prompt with schema-constrained output. No open-weight model reaches the quadratic weighted kappa (QWK) of 0.70 required for operational automated scoring (best QWK 0.604), model size is a weak predictor of agreement, and Gemma-4-31B is statistically tied with the best model, the 744B GLM-5.2, at 6.4x lower token cost. All models share two error patterns: predicted scores cluster in the middle of the scale, and they correlate far less with essay length than human scores do (Spearman $\rho$ = 0.42 vs. 0.73). When 100 human-scored essays are used to map scores onto the human scale (post-hoc calibration), essay length alone (QWK 0.688) outperforms every LLM, whereas combining the three strongest LLMs with length reaches 0.758, comparable to human-human agreement, and largely transfers to unseen prompts. Zero-shot LLM scoring is thus limited by calibration, not model capacity. Code is available at https://anonymous.4open.science/r/close-in-order\_off-in-scale-48D1
