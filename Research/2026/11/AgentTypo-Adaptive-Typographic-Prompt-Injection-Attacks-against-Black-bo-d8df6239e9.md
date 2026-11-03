---
title: "AgentTypo: Adaptive Typographic Prompt Injection Attacks against Black-box Multimodal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.04257"
tags: ["AgentTypo", "提示注入", "多模态Agent"]
---

# AgentTypo: Adaptive Typographic Prompt Injection Attacks against Black-box Multimodal Agents

提出黑盒自适应排版提示注入框架AgentTypo，VWA-Adv上ASR达45%-83%，超CLIP类攻击29-47%。

[阅读原文](https://arxiv.org/abs/2510.04257)

## 内容

arXiv:2510.04257v2 Announce Type: replace-cross
Abstract: Multimodal agents built on large vision-language models are increasingly deployed in open-world settings but remain highly vulnerable to prompt injection. Typographic text-in-image attacks such as FigStep have been evaluated mainly on standalone vision-language models. For agents, user goals, webpage context, and action history make the effect of embedded instructions uncertain, and robustness to behavior-guided, adaptive visual injections remains insufficiently studied. We introduce AgentTypo, a black-box red-teaming framework that launches adaptive typographic prompt injection by embedding optimized text into webpage images. We formulate an attention-guided automatic typographic prompt-injection objective that favors the attacker's expected answer over the clean-page answer, together with task-conditioned visual attention from small question-answering models. A novel black-box optimization method searches text position, contrast, and color. To further strengthen the attack, we develop a multi-LLM system that iteratively refines injection prompts using evaluation feedback and retrieves successful past examples for strategy learning. Experiments on the VWA-Adv and Mind2Web benchmarks show that AgentTypo significantly outperforms state-of-the-art image-based prompt injection attacks. Across seven closed- and open-source model backends, AgentTypo-pro achieves 45%-83% ASR, outperforming the CLIP-based AgentAttack by 29-47% and previous typographic attacks by 25%-37% on VWA-Adv.
