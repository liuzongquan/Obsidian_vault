---
title: "The Override Gap: A Magnitude Account of Knowledge Conflict Failure in Hypernetwork-Based Instant LLM Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.23750"
tags: ["Override Gap", "Doc-to-LoRA", "知识冲突"]
---

# The Override Gap: A Magnitude Account of Knowledge Conflict Failure in Hypernetwork-Based Instant LLM Adaptation

研究超网络适配的知识冲突，提出选择性层增强与冲突感知内化，Gemma深度冲突准确率升至71%。

[阅读原文](https://arxiv.org/abs/2604.23750)

## 内容

arXiv:2604.23750v3 Announce Type: replace-cross
Abstract: Hypernetwork-based methods such as Doc-to-LoRA internalize a document into an LLM's weights in a single forward pass, but struggle when the document contradicts pretraining knowledge. We study this override gap through the competition between the pretrained answer margin and the shift induced by the generated adapter. On 194 Gemma conflicts, baseline accuracy falls from 65.3% in the weakest-prior quartile to 16.3% in the strongest. We introduce two training-free methods: Selective Layer Boosting (SLB), which scales the adapter at its highest-activity layers, and Conflict-Aware Internalization (CA), which chooses between standard and stronger adaptation using a short base-model probe. Strong boosting raises Gemma deep-conflict accuracy from 46.4% to 71.0%, with conflict gains also observed on Mistral-7B and Qwen-4B. Matched-norm controls show that both update magnitude and allocation matter: SLB benefits from the generated layer and direction structure, while global scaling is competitive at the same increment budget. CA offers a workload-dependent recall-latency tradeoff, reaching 98.4% novel recall on Gemma while retaining the strong path's conflict accuracy. KID-Bench provides 486 questions spanning novel recall, mixed knowledge, and prior-graded conflicts, with answer-level semantic evaluation.
