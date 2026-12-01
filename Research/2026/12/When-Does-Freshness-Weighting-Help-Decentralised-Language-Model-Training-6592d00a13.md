---
title: "When Does Freshness Weighting Help Decentralised Language-Model Training?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41249"
tags: ["去中心化训练", "新鲜度加权", "Qwen2.5-7B"]
---

# When Does Freshness Weighting Help Decentralised Language-Model Training?

研究滞后感知的新鲜度加权在去中心化微调中的效果，重放可用性场景下任务均衡准确率提升0.72个百分点。

[阅读原文](https://arxiv.org/abs/2611.41249)

## 内容

arXiv:2611.41249v1 Announce Type: cross
Abstract: Clients fine-tuning a language model together can miss different rounds of training. We study the lag-based rule of Self-inclusive Freshness-weighted Gossip (SFG). This rule, SFG-L, discounts models by an inherited count of missed rounds. We fine-tuned Qwen2.5-7B across 100 clients with different mixtures of eight tasks. At validation-selected learning rates, the estimated gains in task-balanced accuracy over ordinary averaging were 0.72 percentage points under replayed smartphone availability and 0.09 under synthetic outages. At matched rates, the gains were 0.72 and 0.74 points at the lower rate and 0.63 and 0.94 at the higher rate. Neither paired comparison detected a difference in gain between schedules. Under replayed availability at the lower rate, WinoGrande accounted for 80% of the gain. Ordinary averaging retained 53% of the WinoGrande improvement from outage-free fine-tuning and SFG-L retained 87%. Its advantage was 4.23 points on 767 additional items. Under synthetic outages at the higher rate, WinoGrande accounted for 29% of the gain and HellaSwag improved almost as much. Tripling the learning rate helped both rules by 0.41 to 0.85 points and raised WikiText-103 loss. In GPT-124M pretraining, SFG-L lowered perplexity by 13.5% after 900 rounds. From mature checkpoints the gain depended on the learning rate.
