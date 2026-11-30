---
title: "BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37357"
tags: ["BhashaGuard", "印地语", "数据投毒"]
---

# BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks

提出HinToken与HinSent两种印地语投毒攻击，成功率最高68.4%与98.9%，LLM防御可降低约44-46%。

[阅读原文](https://arxiv.org/abs/2611.37357)

## 内容

arXiv:2611.37357v1 Announce Type: cross
Abstract: Transformer architectures have achieved strong performance across a wide range of natural language processing (NLP) tasks globally, including for Indian languages. However, their vulnerability to attacks from security threats has not been adequately evaluated. Hindi, one of the most widely spoken languages, has received relatively limited attention in adversarial and security-focused NLP research. This study evaluates the robustness of a Transformer-based text classification model in Hindi when subjected to data-poisoning attacks. Two trigger-based poisoning strategies, HinToken and HinSent, are introduced to preserve fluency and semantic coherence while manipulating model predictions. Experimental results demonstrate that among the proposed attacks, HinToken and HinSent achieve attack success rates of up to 68.40% and 98.94%, respectively, while maintaining high performance on clean inputs, indicating that poisoned models behave similarly to clean models on benign data. To counter this attack, a large language model (LLM)-based defense strategy is proposed that reduces the average attack success rate by 46.4% and 44.1% for HinToken and HinSent, respectively. The findings reveal significant security risks in Hindi natural language processing systems and emphasize the need for language-aware adversarial evaluation in the Indian language context. The proposed attack and defense framework provides a comprehensive benchmark for evaluating robustness in Indian language text classification and enables the development of more secure and trustworthy NLP systems.
