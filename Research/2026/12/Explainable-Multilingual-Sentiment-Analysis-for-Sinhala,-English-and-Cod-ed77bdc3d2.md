---
title: "Explainable Multilingual Sentiment Analysis for Sinhala, English and Code-Mixed Banking Reviews"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.13545"
tags: ["僧伽罗语", "混合语码", "情感分析"]
---

# Explainable Multilingual Sentiment Analysis for Sinhala, English and Code-Mixed Banking Reviews

构建1.3万条银行评论多语数据集，结合BERT、XLM-R与SHAP/LIME实现可解释情感分析。

[阅读原文](https://arxiv.org/abs/2504.13545)

## 内容

arXiv:2504.13545v2 Announce Type: replace-cross
Abstract: The growth of multilingual and code-mixed communication in the financial sector presents significant challenges for sentiment analysis, particularly in low-resource languages such as Sinhala. Existing NLP models often underperform due to limited annotated data, domain-specific vocabulary gaps, and a lack of transparency. This paper presents a multilingual and explainable sentiment analysis framework that addresses the challenges of low-resource and code-mixed languages by analyzing banking customer feedback in English, Sinhala, and Sinhala-English code-mixed formats. A dataset of 13,000 aspect-tagged banking reviews spanning five key banking aspects is used for evaluation. The framework classifies comments into positive, neutral, or negative sentiment and provides interpretable explanations using SHAP (Shapley Additive Explanations) and LIME (Local Interpretable Model Agnostic Explanations). English sentiment classification is performed using a fine-tuned BERT-base-uncased model, while Sinhala/code-mixed sentiment is handled by a hybrid XLM RoBERTa with a domain-specific lexicon correction approach. The framework achieves 92.3% accuracy and 0.89 F1-score for English, and 88.4% accuracy and 0.84 F1-score for Sinhala/code-mixed data. The proposed system addresses reproducibility, interpretability, and domain adaptation gaps, offering a deployable solution for multilingual financial sentiment monitoring.
