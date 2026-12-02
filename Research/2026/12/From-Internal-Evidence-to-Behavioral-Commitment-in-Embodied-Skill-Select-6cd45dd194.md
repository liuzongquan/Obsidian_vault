---
title: "From Internal Evidence to Behavioral Commitment in Embodied Skill Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00018"
tags: ["技能选择", "VLM", "激活引导"]
---

# From Internal Evidence to Behavioral Commitment in Embodied Skill Selection

研究发现VLM按元数据选技能平均仅43%正确，删去无效技能可提升13-24点准确率。

[阅读原文](https://arxiv.org/abs/2612.00018)

## 内容

arXiv:2612.00018v1 Announce Type: new
Abstract: Agent Skills expose a name and a short description for every skill before any procedure is loaded, and an agent selects a skill from this metadata alone. In this study, we examine where skill selection fails. Across three vision language models and two skill libraries grounded in embodied tasks, selectors choose the correct skill for only 43% of the tasks on average. A wrong selection may arise because the selector misunderstands the task or because it misreads the skill library, and the two failures call for different remedies. To investigate them, we first probe the hidden states before the skill name is written and find the correct skill linearly decodable for 64% to 86% of tasks. Task-relevant information thus remains available even when the selector produces a wrong name. We then test contrastive activation steering, which improves selection accuracy by only 1.6 points on average. Next, we edit the skill library while holding the task and selector fixed. Removing the skills that can never be correct raises accuracy by 13 to 24 points. Swapping the names of the correct skill and a closely related skill makes selectors follow the correct name more often than the correct description. Finally, training with token-level or representation-level supervision improves selection in most settings, while instruction-level probe accuracy remains largely stable. Further analysis of Qwen3-VL-8B indicates greater use of descriptions after training, particularly on EB-ALF, alongside continued sensitivity to skill names. These findings suggest that changes in metadata use contribute to the observed improvements in selection.
