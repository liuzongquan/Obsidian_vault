---
title: "The Grounding Gap: How LLMs Anchor the Meaning of Abstract Concepts Differently from Humans"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08837"
tags: ["抽象概念", "语义扎根", "SAE"]
---

# The Grounding Gap: How LLMs Anchor the Meaning of Abstract Concepts Differently from Humans

复现认知科学实验发现LLM对抽象概念过度依赖词关联，与人类相关性最高仅r=0.37。

[阅读原文](https://arxiv.org/abs/2605.08837)

## 内容

arXiv:2605.08837v2 Announce Type: replace-cross
Abstract: Abstract concepts - justice, theory, availability - have no single perceivable referent; in the human brain, their meaning emerges from a web of experiences, affect, and social context. Do large language models (LLMs) ground abstract concepts in a similar way? We study this by replicating property-generation experiments from cognitive science on 21 frontier and open-weight LLMs. Across models and experiments, we find a consistent pattern: when compared to humans, models rely too heavily on word associations, and underproduce properties tied to emotion and internal states. This yields a large and consistent grounding gap: no model exceeds a Pearson correlation r=0.37 with human responses, compared to a human-to-human ceiling above r=0.9. To better interpret this gap, we also replicate a rating experiment on grounding categories and find that here LLMs align more closely with human judgment, and alignment improves as models get larger. We then use sparse autoencoders (SAEs) to inspect whether this information is also reflected in the models' internal features, and we do identify features connected to grounding dimensions such as "sensorimotor" and "social". These findings suggest that current LLMs can recover grounding dimensions when explicitly queried, but do not recruit them in a human-like way when words are generated freely.
