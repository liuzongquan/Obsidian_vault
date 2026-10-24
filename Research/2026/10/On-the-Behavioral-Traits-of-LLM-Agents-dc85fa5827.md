---
title: "On the Behavioral Traits of LLM Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32776"
tags: ["A-B-D", "Agent人格", "轨迹分析"]
---

# On the Behavioral Traits of LLM Agents

从34.5万条真实Agent轨迹提取行为特征，得到6个稳定因子并量化知识-行动差距。

[阅读原文](https://arxiv.org/abs/2609.32776)

## 内容

arXiv:2609.32776v2 Announce Type: replace
Abstract: Users increasingly describe different AI agents as distinct colleagues to work with. AI personality research aims to quantify such impressions by attributing human- like "traits" to agents. However, existing measures fall short: models' self-reports (S-data) diverge from their actual behavior, while informant ratings from LLM judges (I-data) are costly to scale and cover few everyday scenarios. In this paper, we propose A-B-D to infer traits bottom-up from behavioral data (B-data), namely how agents act on their environment and communicate with users, as recorded in existing trajectories. From 345,667 real-world trajectories spanning 80 models, 12 tasks, and 50 harnesses, we extract 318 candidate features that capture both the actions an agent takes at each step (functional) and the language accompanying them (linguistic). We retain only features that show instance-level stability, cross-task consistency, and model discriminability. Factor analysis of the remaining 79 features uncovers six stable, model-attributable factors, two functional and four linguistic. For example, Claude-Sonnet-4.6 and Kimi-K3 exhibit the most planfulness, whereas GPT-5.5 and GPT-5.6 are the least energetic. Moreover, we quantify the "knowledge-action gap" in the wild: these factors correlate only weakly with self-reported Big Five scores, even for conceptually matched pairs such as extraversion and energetic (r = 0.07, p = 0.58). Our work offers a new lens for understanding AI personality, with implications for users, developers, and researchers from both computer science and social science.
