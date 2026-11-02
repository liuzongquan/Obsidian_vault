---
title: "Heads of Security: Learned Attention Gates Improve Prompt Injection Robustness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37657"
tags: ["Heads of Security", "提示注入防御", "注意力门控"]
---

# Heads of Security: Learned Attention Gates Improve Prompt Injection Robustness

用少量可学习逐头注意力门实现指令与数据分离，RL-Hammer攻击对HoS成功率仅10%，而GPT-OSS-20B为97%。

[阅读原文](https://arxiv.org/abs/2610.37657)

## 内容

arXiv:2610.37657v2 Announce Type: replace-cross
Abstract: We introduce Heads of Security (HoS), a prompt injection defense that enforces instruction-data separation via a small set of learned per-head attention gates. HoS learns how each head should redistribute attention between trusted and untrusted tokens, enabling models to reason over untrusted content without following injected instructions. We evaluate HoS on Llama-3.3-70B-Instruct and GPT-OSS-20B. We compare it against SecAlign++, a state-of-the-art finetuning-based defense, and ASIDE, a defense that, like ours, builds instruction-data separation into the model architecture. We show that HoS offers greater robustness to adaptive attacks, better performance on standard utility benchmarks, and matches top performance on standard agentic prompt injection benchmarks. More specifically, the black-box RL-Hammer attack reaches 97% ASR against GPT-OSS-20B and 85% against SecAlign, but only 10% against HoS. Claudini, a state-of-the-art white-box attack, strengthened against HoS through autoresearch, requires 3 times more FLOPs to reach the same ASR on HoS as it does on GPT-OSS-20B or SecAlign. HoS preserves base-model utility across standard multiple-choice benchmarks and prompting setups, whereas SecAlign and ASIDE degrade in few-shot settings. On agentic benchmarks with static attacks, HoS and SecAlign perform similarly and substantially improve the security-utility trade-off over the base model. ASIDE struggles with tool use, achieving only 10% utility. These results show that prompt injection robustness can be achieved and improved through targeted attention interventions.
