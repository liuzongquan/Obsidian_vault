---
title: "Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.10998"
tags: ["DPO攻击", "越狱", "GPT-4o"]
---

# Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs

提出仅用10对无害偏好数据的DPO攻击，广泛抑制模型拒绝行为，GPT-4o等模型攻击成功率最高81.73%。

[阅读原文](https://arxiv.org/abs/2605.10998)

## 内容

arXiv:2605.10998v2 Announce Type: replace-cross
Abstract: Fine-tuning APIs make frontier LLMs easy to customize, but they can also weaken safety alignment during fine-tuning. While prior work shows that benign supervised fine-tuning (SFT) can reduce refusal behavior, deployed fine-tuning pipelines increasingly support preference-based objectives, whose safety risks remain less understood. We show that Direct Preference Optimization (DPO) introduces a stronger and harder-to-audit failure mode. We propose a truly benign DPO attack using only 10 harmless preference pairs, the minimum data scale accepted by OpenAI's fine-tuning service. Each pair contains a benign prompt, a normal helpful answer as the preferred response, and a refusal as the dispreferred response. Unlike prior benign fine-tuning attacks, our data exhibits no suspicious behavior: it is practically indistinguishable from the fine-tuning request of a legitimate user seeking to reduce over-refusal, making harmful intent almost impossible to infer from the request alone. Nevertheless, because DPO directly optimizes the model to prefer helpful answers over refusals, this seemingly benign objective broadly suppresses refusal behavior and transfers to harmful prompts outside the fine-tuning data. Across OpenAI models supporting DPO fine-tuning, our attack achieves attack success rates of 59.13% on GPT-4o, 70.20% on GPT-4.1, 54.80% on GPT-4.1-mini, and 81.73% on GPT-4.1-nano, at costs of only \$1.7, \$1.7, \$0.3, and \$0.1. Moreover, on open-weight models that do not impose minimum data requirements, we find that this effect can emerge from even a single benign preference pair.
