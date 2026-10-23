---
title: "LLM-Auction: Generative Auction towards LLM-Native Advertising"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.10551"
tags: ["LLM-Auction", "生成式拍卖", "广告"]
---

# LLM-Auction: Generative Auction towards LLM-Native Advertising

提出首个学习式生成拍卖LLM-Auction，把分配建模为偏好对齐，无额外推理成本且近似满足激励性质。

[阅读原文](https://arxiv.org/abs/2512.10551)

## 内容

arXiv:2512.10551v3 Announce Type: replace-cross
Abstract: The commercialization of LLM applications is the next frontier in online advertising, with LLM-native advertising emerging as a promising paradigm by integrating ads into LLM-generated content. However, classic mechanisms are no longer applicable in this setting where the auction object is shifted from discrete ad slots to distributions over LLM outputs, and existing methods are impractical in industrial scenarios due to ignored externalities or high inference costs. To address these issues, we propose LLM-Auction, the first learning-based generative auction mechanism that integrates auction and generation. By formulating the allocation as preference alignment between LLM outputs and a mechanism objective that balances advertisers' value and user experience, we optimize the LLMs to inherently model allocation externalities without extra inference cost. Theoretically, we identify the allocation monotonicity and continuity of the optimal allocation rule of LLM-Auction, and prove that a simple first-price payment rule exhibits favorable incentive properties under this allocation rule. Furthermore, we build an LLM-as-a-judge simulation environment for quantitative evaluation, and experiments demonstrate that LLM-Auction achieves the state-of-the-art allocation efficiency while approximately satisfying key mechanism properties.
