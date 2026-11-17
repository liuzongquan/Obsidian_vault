---
title: "Beyond Controllability: Speaker Diversity in Instruction-Guided Text-to-Speech"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19030"
tags: ["ITTS", "说话人多样性", "语音合成"]
---

# Beyond Controllability: Speaker Diversity in Instruction-Guided Text-to-Speech

论文审计7个指令引导TTS系统的说话人多样性，发现所有系统音色分布明显窄于真实语音。

[阅读原文](https://arxiv.org/abs/2611.19030)

## 内容

arXiv:2611.19030v1 Announce Type: new
Abstract: Instruction-guided text-to-speech (ITTS) lets users specify voice properties in natural language. Applications from conversational AI character voices to synthetic training data for downstream speech models depend on the system producing many distinct voices when the same broad category is requested repeatedly. No prior work audits whether ITTS outputs are in fact diverse, either compared to real speech or across attribute values. We evaluate seven open-source ITTS systems using speaker embeddings whose representational capacity we independently validate. Every system produces speaker distributions markedly narrower than real speech. Furthermore, female prompts produce less diverse voice pools than male prompts across most systems. In contrast, accent and emotion prompts barely alter speaker diversity in most systems, but reveal a strong controllability bias toward North American English and neutral speech. These results show that diversity and controllability capture complementary weaknesses, neither of which alone is sufficient to evaluate ITTS. Our code and data are available at https://github.com/dlion168/ITTS-Speaker-Diversity.
