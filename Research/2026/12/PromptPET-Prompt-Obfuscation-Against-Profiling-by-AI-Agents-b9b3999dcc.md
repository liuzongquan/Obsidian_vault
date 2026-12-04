---
title: "PromptPET: Prompt Obfuscation Against Profiling by AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.02932"
tags: ["PromptPET", "提示混淆", "用户画像"]
---

# PromptPET: Prompt Obfuscation Against Profiling by AI Agents

按敏感单元选择脱敏、抽象、替换或诱饵动作，提示混淆的单位效用隐私提升3.3倍。

[阅读原文](https://arxiv.org/abs/2607.02932)

## 内容

arXiv:2607.02932v2 Announce Type: replace-cross
Abstract: Privacy is an important challenge when users interact with AI agents, since users share sensitive information, explicitly or implicitly, and AI agents provider can use this information for user profiling. In this paper, we aim to protect user privacy via a user-side approach that obfuscates sensitive information in a user prompt before it is sent, while preserving enough information to elicit a useful response from the chatbot. This approach faces an inherent tradeoff: what an AI agent needs to produce a personalized and detailed response is largely what it uses to profile the user. To that end, we consider, evaluate, and compare four different obfuscation actions, namely redact, abstract, replace, and a novel decoy that we introduce, which keeps the true information, hides it among plausible alternatives that the online AI agent answers separately, and retains only the answer to the true one. First, we systematically evaluate each obfuscation action independently in terms of the privacy-utility tradeoff it achieves. Second, we propose PromptPET, which follows a decision rule set to select an obfuscation action for each sensitive unit based on the unit context. The rule set is searched by an LLM-based optimizer that iteratively proposes and refines rules based on their measured privacy and utility. On real user queries, PromptPET delivers 3.3x more privacy per unit of utility cost than the strongest prior approach and reaches 1.4x higher privacy. Its advantage holds at the user level, where the provider accumulates a profile across all of a user queries.
