---
title: "Investigating and Alleviating Harm Amplification in LLM Interactions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.02423"
tags: ["HarmAmp", "多轮危害放大", "TrajSafe"]
---

# Investigating and Alleviating Harm Amplification in LLM Interactions

提出多轮危害放大基准HarmAmp与主动监控器TrajSafe，降低多轮交互危害且保持低过度拒答。

[阅读原文](https://arxiv.org/abs/2606.02423)

## 内容

arXiv:2606.02423v2 Announce Type: replace
Abstract: Large language models (LLMs) can serve as helpful assistants, yet they can equally function as harm amplifiers that enable malicious users to achieve harmful outcomes beyond their capabilities through extended interactions. This risk manifests along two axes, i.e., democratizing domain expertise that allows novices to produce specialized harmful content, and scaling harmful operations at volumes that manual effort cannot match. Existing works, however, often overlook how LLMs compound harm across multi-turn conversations. We introduce HarmAmp, a new benchmark for multi-turn harm amplification scenarios spanning twelve risk categories. Each scenario is grounded in real-world threats and satisfies rigorous criteria, i.e., substantive amplification, operational specificity, and multi-turn necessity. We further propose TrajSafe, a proactive monitor that anticipates harmful trajectories and intervenes through actions such as probing users' genuine intents and steering the models towards safer completion. Our extensive experiments demonstrate that TrajSafe significantly reduces the harmfulness incurred in multi-turn interactions while preserving a low over-refusal rate and the target model's general capabilities. Our work offers a promising paradigm to alleviate the nuanced safety risks in LLM interactions.
