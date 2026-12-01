---
title: "Reliable Financial Named Entity Recognition Under Domain Shift: Confidence Estimation and Selective Prediction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.19558"
tags: ["金融NER", "选择性预测", "置信度估计"]
---

# Reliable Financial Named Entity Recognition Under Domain Shift: Confidence Estimation and Selective Prediction

在SEC文件、财经新闻与社媒三档域偏移下评估置信度与弃权策略，发现置信度排序随域偏移变化。

[阅读原文](https://arxiv.org/abs/2608.19558)

## 内容

arXiv:2608.19558v3 Announce Type: replace
Abstract: Financial AI systems often train information extractors on one textual register and deploy them across filings, news, and user-generated content, and standard F1 scores do not indicate which predictions remain safe to automate when that input distribution changes. We study confidence estimation and selective prediction for financial named entity recognition (NER) on a three-tier stress test spanning SEC filings, financial news, and general-topic social media as an extreme out-of-domain condition, evaluating a BERT tagger and LoRA-tuned Qwen2.5-0.5B/1.5B models with five inference-time confidence signals, three training seeds, and bootstrap intervals. Confidence rankings themselves change under shift: whole-output probability is the strongest in-domain error detector but deteriorates out of domain, whereas entity-span probability and self-consistency are more robust; self-consistency is also better calibrated without post-hoc fitting. Abstention reduces sentence error from 34.3% to below 2% on the highest-confidence 40% of in-domain inputs and remains useful on financial news, but recovers no usefully large clean subset under the extreme social-media shift. These results motivate a staged deployment strategy that detects severe distribution shift upstream before applying prediction-level confidence gating.
