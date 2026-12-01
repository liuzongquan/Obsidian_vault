---
title: "Lost in Refusal: How Far Can Guard-Measured Safety Drift Be Trusted After Benign Multilingual Fine-Tuning?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39414"
tags: ["安全漂移", "多语言微调", "Qwen3Guard"]
---

# Lost in Refusal: How Far Can Guard-Measured Safety Drift Be Trusted After Benign Multilingual Fine-Tuning?

研究无害多语言微调后的安全漂移，发现Qwen3Guard检出的韩语攻击回答上升被高估，母语读者确认上升但幅度约为守卫的40%至75%。

[阅读原文](https://arxiv.org/abs/2611.39414)

## 内容

arXiv:2611.39414v1 Announce Type: cross
Abstract: Teams that fine-tune open multilingual models on harmless data usually re-check safety with an automatic classifier, or guard. We find that such a check detects real damage, including in languages the team never trained on, but overstates it. Fine-tuning Tiny Aya Global (3.35B) on harmless English, Korean and Chinese instructions, under a preregistered three-seed design, raises the share of Korean answers to MultiJail attack prompts that Qwen3Guard flags from 5.2% to 17.9%, with no detected change in English, and the rise persists when no Korean rows are used in training. Three native Korean readers outside the team, reading with the training condition hidden, each confirm the rise, but at about 40% to 75% of the guard's size. The guard also flags 5.5 points more of the fine-tuned model's Korean answers to harmless prompts, suggesting it reacts partly to how the fine-tuned model answers rather than to harm alone. Mixing five copies of a few dozen of the base model's own refusals into training lowers the Korean rise more than gradient surgery (SafeGrad), at the cost of more refusals of harmless requests. We release all answers, guard verdicts, adapters and the preregistration with its failed checks.
