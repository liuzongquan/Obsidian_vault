---
title: "Transplanting, inverting, and preventing a misalignment persona: LoRA versus full fine-tuning in Qwen2.5-32B"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.04510"
tags: ["涌现失配", "LoRA", "人格方向"]
---

# Transplanting, inverting, and preventing a misalignment persona: LoRA versus full fine-tuning in Qwen2.5-32B

在Qwen2.5-32B发现失配人格方向具因果性，rank-32 LoRA会招募而全参微调不会。

[阅读原文](https://arxiv.org/abs/2607.04510)

## 内容

arXiv:2607.04510v3 Announce Type: replace-cross
Abstract: We show that emergent misalignment (EM), broad misbehaviour from narrow harmful fine-tuning, is mediated in open-weights Qwen2.5-32B by a latent persona direction that is causal. Recruitment of the direction is method-conditional, and in the tested Qwen2.5 settings it can be screened for and mitigated. Transplanting the direction into a model that shares only pretraining with its source induces broad EM ($2.83 \pm 0.26\%$ misaligned, against a random-direction floor of ${\sim}1.1\%$); ablating a model's own direction roughly halves an overt inducer's broadcast ($21\%$ to $10\%$). On Qwen2.5-32B, rank-32 rs-LoRA on insecure code recruits the persona ($3.4\%$ misaligned, seeds 1-4 pooled) while full fine-tuning on identical data does not ($0.3\%$) and moves against the persona axis in the instruct lineage, the far-inducer, high-capacity exception consistent with a representational-distance $\times$ capacity account. If this held beyond Qwen2.5-32B, the recruiting method would also be the economical one, since low-rank PEFT is the cheaper regime at scale. Steering a bad-medical full-fine-tuning run away from the direction during training raises the broadcast, from ${\sim}19\%$ to ${\sim}28\%$ in Qwen2.5-32B and from ${\sim}24\%$ to ${\sim}50\%$ in Qwen2.5-7B, while matched random controls stay at or below baseline, replicated across three training seeds at each scale -- so the persona's causal role is itself conditional, and removing the direction is no blanket recipe. Because recruitment is a loss-reducing shortcut that capacity renders redundant, the tested instances bear this out: persona loss-relevance orders four inducers' broadcasts rank-perfectly, inoculation removes recruitment selectively ($4.75\%$ to $0.0\%$, code coherence $65\%$ to $87\%$), and fine-tuning orthogonal to the single behaviour-derived axis reduces EM persona-specifically.
