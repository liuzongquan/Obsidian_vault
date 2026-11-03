---
title: "JailbreakOPT: Iterative Jailbreak Prompt Optimization with Macro-Action"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11425"
tags: ["JailbreakOPT", "宏动作", "越狱攻击"]
---

# JailbreakOPT: Iterative Jailbreak Prompt Optimization with Macro-Action

把可复用提示变换组合成宏动作并学习选择策略，越狱成功率优于单动作与迭代优化基线。

[阅读原文](https://arxiv.org/abs/2606.11425)

## 内容

arXiv:2606.11425v2 Announce Type: replace-cross
Abstract: Jailbreak attacks expose persistent safety weaknesses in large language models (LLMs), but existing stateless single-turn methods face a trade-off: hand-crafted prompts are expressive but static, while iterative prompt optimization can adapt but often relies on low-level mutations that require many target-model responses. We propose JailbreakOPT, a method that maintains a library of reusable prompt transformations (actions) and composes them into macro-actions for within-episode search, generating standalone attack prompts. To reuse experience across episodes, JailbreakOPT learns an action-selection policy using contextual Thompson sampling and outcomes from prior search paths. Experiments across multiple LLMs and benchmarks show that JailbreakOPT improves attack success rate (ASR) over single-action and iterative baselines. More broadly, exploration and exploitation over human-designed attack strategies can help probe residual vulnerabilities and identify failure patterns that may inform defenses aimed at broader classes of attacks.
