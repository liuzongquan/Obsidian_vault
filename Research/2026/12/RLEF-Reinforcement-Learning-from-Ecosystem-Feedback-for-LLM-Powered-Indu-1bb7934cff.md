---
title: "RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03359"
tags: ["RLEF", "广告推荐", "生态反馈"]
---

# RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval

提出RLEF用生态反馈构造排序奖励后训练LLM生成器，recall@200提升10.6%，线上首屏指标+2.1%。

[阅读原文](https://arxiv.org/abs/2612.03359)

## 内容

arXiv:2612.03359v1 Announce Type: new
Abstract: Industrial recommendation systems increasingly use LLM-generated content as input, but the generators are still trained primarily with language-level objectives that ignore the retrieval outcomes their content induces. Attributed conversions appear to provide the missing supervision, but each conversion reflects a specific interaction. The resulting signal is sparse and does not generalize across the broader candidate set. We propose Reinforcement Learning from Ecosystem Feedback (RLEF), which combines attributed conversions with qualified off-loop engagement and turns them into a rank-based reward over the serving candidate index. For mobile app advertising on a major platform, we post-train an LLM generator with on-policy rollouts scored by the frozen production encoder and serving-time candidate index, rewarding profiles that rank feedback targets ahead of hard-negative competitors. Across five independent offline runs, RLEF improves recall@200 by 10.6% over a strong reward-filtered distillation baseline. Reward-source controls show that ecosystem feedback supplies most of the gain, while evaluations with nine dense encoders show transfer beyond the training embedding space. We deployed in two stages. A first launch introduced the semantic-profile path with a zero-shot generator and lifted the App Ads topline metric by 2.1% and conversion rate by 1.0%. A follow-up launch of the RLEF-trained generator, with an updated candidate ordering, added a further 2.79% and 0.8%, respectively.
