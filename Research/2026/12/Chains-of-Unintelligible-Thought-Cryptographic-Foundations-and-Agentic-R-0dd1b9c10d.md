---
title: "Chains of Unintelligible Thought: Cryptographic Foundations and Agentic Risks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00105"
tags: ["zk-CoT", "思维链监控", "弱PRF"]
---

# Chains of Unintelligible Thought: Cryptographic Foundations and Agentic Risks

定义零知识思维链，证明其等价于单次前向计算弱PRF，并展示Agent可硬编码。

[阅读原文](https://arxiv.org/abs/2612.00105)

## 内容

arXiv:2612.00105v1 Announce Type: cross
Abstract: Chain-of-Thought (CoT) monitoring is a prominent method for AI oversight. However, it remains a concern that a model could carry out an unprompted or unapproved computation while leaving no warning in its CoT. Drawing on zero-knowledge (Goldwasser et al., 1985), we define zero-knowledge CoT (zk-CoT). Informally, a zk-CoT reveals no information to an efficient monitor about the intermediate steps of an "unapproved" computation, beyond what can be inferred from the input, an "approved" computation, and the final unapproved result.
We characterize and empirically study zk-CoT for a canonical task that requires a CoT, the word problem over $S\_5$. Under a standard hardness assumption, we prove that achieving zk-CoT is equivalent to computing a cryptographic weak pseudorandom function (weak PRF) in a single forward pass. Specifically, masking the hidden state with a weak PRF suffices to construct zk-CoT, and conversely, any weaker encoding leaks signal that a monitor can amplify via queries into exact hidden state recovery. Empirically, we show that a frontier coding agent (gpt-6-astra in Codex) can hardcode exact network weights for a weak PRF in under 15 minutes and wrap them around a fine-tuned Qwen3-0.6B model so that probes on its CoT recover the hidden state no better than random chance.
Altogether, our results uncover a sharp asymmetry between two paths to zk-CoT. Emergent zk-CoT faces a barrier, since training would have to stumble onto a cryptographic function by accident. Deliberate zk-CoT faces a surprisingly low bar, since an agent can bypass training and hardcode a weak PRF directly into weights. While CoT-only monitoring may therefore work against emergent obfuscation, defending against deliberate tampering requires oversight that guards against unauthorized weight or architecture changes and inspects model internals alongside CoTs.
