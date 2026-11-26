---
title: "PersonaFactory: Stylistic User Prompt Augmentation with Synthetic Persona Bank"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34785"
tags: ["用户画像", "提示增强", "多语言对话"]
---

# PersonaFactory: Stylistic User Prompt Augmentation with Synthetic Persona Bank

提出PersonaFactory生成74万结构化用户画像与124万条85语言风格化对话用于训练评测。

[阅读原文](https://arxiv.org/abs/2611.34785)

## 内容

arXiv:2611.34785v1 Announce Type: cross
Abstract: Large language models increasingly replace real people in the AI development pipeline, as they are used to generate training dialogues at scale and to drive alignment and evaluation. However, out-of-the-box models produce monolingual and stylistically flat texts as synthetic user prompts, failing to replicate the real user-AI communication mechanics. We present PersonaFactory, an end-to-end pipeline that generates detailed user personas and uses them to augment existing user prompts from their point of view, producing a bank of over 740000 structured synthetic personas detailing their background and communication behaviors, and a corpus of roughly 1.24 million persona-styled synthetic conversations spanning 85 languages. We evaluate the effect of personal features on style adoption and intent preservation, using an LLM-judge and heuristic metrics to assess augmentation fidelity together with the downstream impact on assistant persona control through training data. Results show that our structured, attribute-based style representation enables per-axis control and better intent preservation at comparable style fidelity than free-text persona descriptions used in existing methods. A human expert evaluation found the augmented conversations plausible, with favorable ratings for intent preservation, style naturalness, and multilingual authenticity. Finally, PersonaFactory conversations achieve comparable performance to original training data on capability benchmarks, are preferred on real user prompts at equal reply length, and adapt their reply style more closely to users without explicit steering.
