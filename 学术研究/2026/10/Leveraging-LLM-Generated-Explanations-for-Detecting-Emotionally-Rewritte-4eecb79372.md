---
title: "Leveraging LLM-Generated Explanations for Detecting Emotionally Rewritten Fake News"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 73
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.08835"
tags: ["假新闻检测", "情感改写", "门控交叉注意力"]
---

# Leveraging LLM-Generated Explanations for Detecting Emotionally Rewritten Fake News

研究保留事实的情感改写下的假新闻检测，提出门控交叉注意力框架融合LLM生成解释并提升多情感条件下表现。

[阅读原文](https://arxiv.org/abs/2610.08835)

## 内容

arXiv:2610.08835v2 Announce Type: replace-cross
Abstract: The spread of fake news may cause severe social consequences. Existing fake news detection methods mainly focus on stylistic variations or incorporate external information such as explanations. However, news articles are often rewritten under different emotional backgrounds while preserving their underlying factual claims, which may affect the robustness of detection models. In this work, we investigate fake news detec- tion under fact-preserving emotional variations. To study this problem, we construct emotion-rewritten test sets and generate explanations from the original news articles as stable background knowledge. We then propose a Gated Cross Attention (GCA) framework that adaptively integrates emotionally rewritten news with the corresponding explanations, enabling the model to focus on informative explanation content while reducing potential mismatches caused by emotional reframing. Experiments on PolitiFact, GossipCop, and LUN demonstrate that the proposed method achieves notable improvements under multiple emotional conditions on PolitiFact and LUN, while maintaining competitive performance on GossipCop. We further analyze the effects of explanation guidance and gating mechanisms under different emotional conditions. Our code and data are available at: https://github.com/Flulike/fakenews gca .
