---
title: "SPECTRA: Revealing the Full Spectrum of User Preferences via Distributional LLM Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.24189"
tags: ["SPECTRA", "偏好分布", "长尾"]
---

# SPECTRA: Revealing the Full Spectrum of User Preferences via Distributional LLM Inference

提出SPECTRA用微调LLM的token分数读出类别偏好分布，在MovieLens等数据集上将JS散度降低38-44%并提升长尾类别曝光。

[阅读原文](https://arxiv.org/abs/2509.24189)

## 内容

arXiv:2509.24189v5 Announce Type: replace
Abstract: Large language models (LLMs) often represent user preferences by generating ranked item lists. These lists can overrepresent frequent categories and omit long-tail interests. We instead treat preference prediction as an LLM classification task, where a fine-tuned LLM assigns a probability to each category. Given a user's interaction history, we estimate the share of future interactions in each category. We propose SPECTRA (Softmax Probing for Extracted Category-level Token Readouts and Analysis), which reads a distribution over interpretable preference categories from a fine-tuned LLM's token scores. We evaluate SPECTRA on MovieLens, Yelp, and a large-scale short-video platform. SPECTRA delivers (i) distributional alignment, reducing Jensen-Shannon divergence to the empirical preference distribution by 38--44% across public datasets; (ii) long-tail recovery with cross-user fairness, raising top-3 category exposure entropy by $23%$ on MovieLens and producing a larger gain on tail-preference users than on head-preference users; and (iii) downstream application value, with a 41--46% category-NDCG boost on MovieLens and Yelp, and an increase in long-tail NDCG@$20$ from $0.024$ to $0.197$ against a production ranker on logged short-video data.
