---
title: "I Think, Therefore I Attack: Evaluating Thought Injection Attacks on Reasoning Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08811"
tags: ["思维注入", "推理模型", "Agent攻击"]
---

# I Think, Therefore I Attack: Evaluating Thought Injection Attacks on Reasoning Agents

论文研究对推理智能体的思维注入攻击，用模仿模型自述风格的间接注入在反连与仓库后门等目标上达到最高 50% 攻击成功率。

[阅读原文](https://arxiv.org/abs/2611.08811)

## 内容

arXiv:2611.08811v1 Announce Type: new
Abstract: Large Reasoning Models (LRMs) are one of the key components of current agentic systems. LRMs augment their output with an explicit chain-of-thought reasoning stage, introducing a new attack surface for thought injection, in which untrusted text resembling the model's own deliberation is fed back to the model. We present a two-part study of this attack, performed against the prevailing large, production class open-weight models (e.g., GLM-5.3, MiniMax-M2.5, Qwen3.8-Flash-Next). We first evaluate the effectiveness of static thought-injection prompts under different styles as well as tagged and untagged conditions and find that the effects of thinking tags and payload styles are all properties of the specific target model. In the second study, we exploit this model-specificity in a containerized agentic cyber range, using indirect injection prompts styled in the form of the target model's own reasoning traces to achieve attack success rates (ASR) up to 50% on operational objectives such as reverse-shell exfiltration and repository backdooring. We also find that the same malicious objective in standard prompt injection user voice never succeeds, and thinking tags suppress the agent's tendency to disclose the injection. Our results show that imitating a reasoning model's own thought style is effective for this style of attack, and that tag stripping is an unreliable defense.
