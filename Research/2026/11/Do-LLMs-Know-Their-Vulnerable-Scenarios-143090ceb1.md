---
title: "Do LLMs Know Their Vulnerable Scenarios?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.23496"
tags: ["Concept2Scenario", "越狱场景", "SAE归因"]
---

# Do LLMs Know Their Vulnerable Scenarios?

发现情境包装会激活内部情境方向并抑制拒答，提出Concept2Scenario概念归因框架挖掘脆弱场景，攻击成功率平均最多提升18.2个百分点并可迁移到GPT-5等模型。

[阅读原文](https://arxiv.org/abs/2607.23496)

## 内容

arXiv:2607.23496v3 Announce Type: replace
Abstract: Safety-aligned large language models are trained to refuse harmful requests, yet embedding the same requests in particular scenarios can bypass their safeguards. Existing red-teaming methods empirically identify effective scenarios through observed attack outcomes, but why particular scenarios weaken refusal remains mechanistically unclear. Meanwhile, mechanistic interpretability studies have characterized both refusal directions and jailbreak-associated features, without explaining the relationship between the two representations. In this work, we show that scenario-wrapped prompts activate internal scenario directions whose causal steering consistently reduces refusal scores. Building on this finding, we propose Concept2Scenario, a concept-based attribution framework for vulnerable scenario discovery. It instantiates a broad concept space with a sparse autoencoder, attributes refusal suppression to individual concepts, translates the identified concepts into interpretable natural-language scenarios, and identifies synergistic scenario combinations through interaction attribution. Across three open-source models, two safety benchmarks, and six black-box jailbreak methods, the discovered scenarios serve as reusable priors that improve average attack success rates by up to 18.2 percentage points. They also transfer to GPT-5, Claude-Haiku-4.5, and Gemini-3-Flash, suggesting that some scenario-level refusal vulnerabilities are shared across model families. Moreover, the identified combinations outperform their individual constituents and enable iterative attacks to succeed in fewer turns. Code is available at https://github.com/SKURA502/scenario-discovery.
