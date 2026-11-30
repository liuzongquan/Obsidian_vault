---
title: "InterRole: Late-Binding Interaction Evidence for Participant-Grounded Two-Person Motion Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36812"
tags: ["InterRole", "双人动作理解", "参与者绑定"]
---

# InterRole: Late-Binding Interaction Evidence for Participant-Grounded Two-Person Motion Understanding

InterRole用延迟绑定分别保留参与者与有序交互证据，缓解双人动作描述中角色混淆。

[阅读原文](https://arxiv.org/abs/2611.36812)

## 内容

arXiv:2611.36812v1 Announce Type: new
Abstract: Describing a two-person interaction requires knowing not only what happens but who does what to whom. We find that current motion-language models largely lack this ability: a strong two-person baseline gives both people the same description in 67.8% of interactions, and when the two motion streams are exchanged, its participant and relation descriptions stay attached to the input slots instead of following the people. We formalize participant grounding as a swap-consistency law over four semantic views, introduce reference-free counterfactual and probing diagnostics, and attribute the failure to fusing the participants before the requested view is known (provably fatal in the invariant limit). We propose late binding, instantiated in InterRole: a Role-Resolved Interaction Learner keeps partner-conditioned participant evidence and ordered pair evidence separately addressable, and a Contextual Evidence Reader binds it to each requested view before a LoRA-adapted language model generates the description. InterRole reduces identical participant descriptions to 19.7%, makes relation descriptions follow the swapped direction in 87.1% of asymmetric interactions (baselines: at most 26.5%), improves generation on all four views, consistently improves over the baseline zero-shot on InterHuman (identical participant descriptions: 74.6% to 27.9%), and its representation supports downstream applications such as role-aware retrieval and dual-humanoid robot interaction.
