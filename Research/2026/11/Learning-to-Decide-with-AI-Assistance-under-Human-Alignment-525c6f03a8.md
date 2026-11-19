---
title: "Learning to Decide with AI Assistance under Human-Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.12646"
tags: ["人机对齐", "AI辅助决策", "在线学习"]
---

# Learning to Decide with AI Assistance under Human-Alignment

将AI辅助二分类决策建模为在线上下文学习，给出遗憾下界，并证明AI与人类置信度对齐可降低学习复杂度。

[阅读原文](https://arxiv.org/abs/2605.12646)

## 内容

arXiv:2605.12646v3 Announce Type: replace-cross
Abstract: It is widely agreed that when AI models assist decision-makers in high-stakes domains by predicting an outcome of interest, they should communicate the confidence of their predictions. However, empirical evidence suggests that decision-makers often struggle to determine when to trust a prediction based solely on this communicated confidence. In this context, recent theoretical and empirical work suggests a positive correlation between the utility of AI-assisted decision-making and the degree of alignment between the AI confidence and the decision-makers' confidence in their own predictions. Crucially, these findings do not yet elucidate the extent to which this alignment influences the complexity of learning to make optimal decisions through repeated interactions. In this paper, we address this question in the canonical case of binary predictions and binary decisions. We first show that this problem is equivalent to a two-armed online contextual learning problem with full feedback, and establish a lower bound of $\Omega (\sqrt{|H| \cdot |B| \cdot T} )$ on the expected regret any learner can attain, where $H$ and $B$ denote the sets of human and AI confidence values. We then demonstrate that, under perfect alignment between AI and human confidence, a learner can attain an expected regret of $O(\sqrt{|H| \cdot T\log T})$ and, when $\sqrt{|H|} = O(\log T)$ and $B$ is countable, a non-trivial generalization of the Dvoretzky-Kiefer-Wolfowitz inequality improves the regret bound to $O(\sqrt{T\log T})$. Taken together, these results reveal that alignment can reduce the complexity of learning to make decisions with AI assistance. Experiments on real data from two different human-subject studies where participants solve simple decision-making tasks assisted by AI models show that our theoretical results are robust to violations of perfect alignment.
