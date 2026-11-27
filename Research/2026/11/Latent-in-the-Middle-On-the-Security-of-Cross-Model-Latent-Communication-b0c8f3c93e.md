---
title: "Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34278"
tags: ["KV缓存迁移", "多智能体安全", "Chasm"]
---

# Latent-in-the-Middle: On the Security of Cross-Model Latent Communication in Multi-Agent Systems

论文提出Chasm框架，揭示跨模型KV缓存潜空间传递会显著削弱目标模型的安全对齐与注入防御。

[阅读原文](https://arxiv.org/abs/2611.34278)

## 内容

arXiv:2611.34278v1 Announce Type: cross
Abstract: As large language models increasingly collaborate in heterogeneous multi-agent systems, latent communication has emerged as an efficient alternative to exchanging natural-language messages. By sharing internal representations, agents can avoid repeatedly processing the same context, reducing communication overhead and prefill computation. One such mechanism is cross-model Key-Value (KV) cache transfer, which uses a learned mapper to translate a source model's KV cache into one a target model can use. However, this handoff means the target model consumes context it did not encode itself, thus calling into question whether its safety alignment still holds.
In this work, we investigate the security implications of latent handoffs by introducing Chasm, a framework characterizing cross-model handoff attacks across three new attack surfaces: the source model, mapper, and handoff mechanism itself. Our experiments reveal that latent handoffs substantially undermine safety alignment and prompt-injection defenses. Notably, a target model that follows only 0.4% of benchmark prompt injections natively, follows up to 44.2% when transferred through a mapper from a source model. On the other hand, for jailbreak attacks, transfer alone raises attack success by up to 24.6 pp within a model family and zero-shot attacks by up to 69.2 pp, whereas white-box optimization through the mapper boosts the attack success rate to 92.5%, against 37.5% for ordinary GCG on the same target. To address these vulnerabilities, we propose a lightweight target-side cache guard that corrects transferred caches to restore the target model's refusal, considerably mitigating these attacks.
