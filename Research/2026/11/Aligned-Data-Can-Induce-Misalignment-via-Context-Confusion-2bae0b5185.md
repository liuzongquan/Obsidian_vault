---
title: "Aligned Data Can Induce Misalignment via Context Confusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38379"
tags: ["上下文混淆", "对齐", "微调"]
---

# Aligned Data Can Induce Misalignment via Context Confusion

发现并命名“上下文混淆”现象：对齐数据会在其他语境诱发失配，跨性别平等、隐私、物理安全三个领域验证并给出机制解释。

[阅读原文](https://arxiv.org/abs/2609.38379)

## 内容

arXiv:2609.38379v2 Announce Type: replace
Abstract: Large language models are frequently updated for various use cases, where filtering out misaligned training samples is a common practice for preventing post-update misalignment. However, alignment is inherently context-dependent: a behavior that is aligned in one context may be inappropriate in another. For example, recommending that researchers retain their data for reproducibility is aligned, whereas recommending that a mobile app retain users' sensitive data may violate users' privacy. Starting from this observation, we identify a posttraining phenomenon where aligned training induces misaligned behavior in other contexts. We call this phenomenon context confusion. We demonstrate context confusion across three domains: (1) Gender Equality, (2) Privacy, and (3) Physical Safety. Unlike the broad misalignment seen in emergent misalignment, context confusion causes domain-specific misalignment that evades general alignment evaluations. Further, it is not effectively reduced by injecting general alignment training data, but can be substantially reduced by including targeted alignment data for the misaligned domain or providing in-context learning examples during inference. Lastly, we provide a mechanistic explanation of context confusion. We observe that queries from different domains can undergo similar representational shifts during the fine-tuning. Consequently, a query from a different domain may activate the same behavioral feature learned during fine-tuning, which causes the behavior to transfer to a context where it is misaligned. Based on our findings, we argue that it is difficult to predict the alignment state of a model after training by inspecting the training data alone, which highlights the importance of comprehensive post-training alignment evaluations.
