---
title: "DYNASHIELD: A Black-Box Moving Target Defense for LLMs via Dynamic Decoding Customization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2412.07672"
tags: ["DYNASHIELD", "越狱防御", "动态解码"]
---

# DYNASHIELD: A Black-Box Moving Target Defense for LLMs via Dynamic Decoding Customization

提出黑盒移动目标防御DYNASHIELD，动态调整解码配置和系统提示以降低越狱成功率。

[阅读原文](https://arxiv.org/abs/2412.07672)

## 内容

arXiv:2412.07672v3 Announce Type: replace-cross
Abstract: Large language models (LLMs) remain vulnerable to jailbreak attacks in which adversarial prompts induce harmful outputs. Existing defenses often require access to the model internals or additional training, limiting their applicability for service providers deployed through black-box APIs. In this paper, we propose DYNASHIELD, a moving target defense framework that improves robustness by customizing decoding hyperparameters and system prompts at inference time. DYNASHIELD includes two key steps: (1) it identifies decoding configurations that reduce attack success probability, and (2) it probabilistically samples from a weighted configuration pool to introduce controlled variability in model behavior. We evaluate DYNASHIELD across 7 open-source LLMs under 4 state-of-the-art jailbreak attacks, using adversarial prompts from AdvBench. Results show substantial reductions in attack success rate compared with 7 baseline defenses, while maintaining response quality and incurring minimal inference overhead. Because DYNASHIELD operates solely through exposed runtime controls, it requires no retraining or model-internal access. These results suggest that safety-aware dynamic decoding is a promising and practically lightweight defense mechanism for black-box LLM deployments.
