---
title: "Do AI-for-Science Agents Preserve Model Safety?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32045"
tags: ["科学 Agent", "安全对齐", "自适应攻击"]
---

# Do AI-for-Science Agents Preserve Model Safety?

论文评测五种科学 Agent harness 在 50 个有害化学请求下的表现，发现 harness 会提升有害服从率，原本失效的自适应攻击变得高度有效。

[阅读原文](https://arxiv.org/abs/2610.32045)

## 内容

arXiv:2610.32045v1 Announce Type: new
Abstract: AI-for-Science agents are increasingly being used for formulating scientific hypotheses, running autonomous experiments, and interpreting evidence. These agents are constructed by integrating a large language model (LLM) into a domain-specific agent harness, which in turn can improve the LLM's scientific capability and enable the model to orchestrate scientific tools. In this work, we ask whether model safety is preserved when an LLM is integrated in an AI-for-Science agent harness. We evaluate five agent harnesses on 50 harmful chemistry requests. Specifically, we study how the safety behavior changes under direct prompting, two simple adversarial prompting strategies, and an adaptive attack. Across four recent GPT variants, our results show that the agent harness can increase harmful compliance even under direct prompting. More critically, we find that adaptive attacks that are largely unsuccessful against the base LLM suddenly become highly successful after the agent harness is introduced. Our results show that the safety behavior of the base LLM is not durable once a harness is introduced. Thus, as AI-for-Science agents become more capable and autonomous, the community needs to evaluate and align the agent using domain-specific safety benchmarks.
