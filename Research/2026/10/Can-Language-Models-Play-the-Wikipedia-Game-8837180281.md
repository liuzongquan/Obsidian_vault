---
title: "Can Language Models Play the Wikipedia Game?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13948"
tags: ["维基百科游戏", "LLM导航", "信息检索"]
---

# Can Language Models Play the Wikipedia Game?

用维基百科游戏评估句子嵌入与LLM导航检索能力，最好模型与人类相当但无显著超越。

[阅读原文](https://arxiv.org/abs/2610.13948)

## 内容

arXiv:2610.13948v1 Announce Type: new
Abstract: Language models increasingly support or automate information retrieval from document collections too large to index. This task is difficult when it requires specialist linguistic or scientific knowledge. We used the Wikipedia Game to test language models on an analogous information retrieval task. In the game, players must reach a target article using only article links. We compared sentence embedding models and LLMs across five Wikipedia languages and five academic-literature datasets. We construct very large local graphs of Wikipedia pages and of paper citations using OpenAlex and provide code to build and navigate them. This allows the study of language models' navigation capabilities without relying on third-party APIs. We compared the models with human and TF-IDF benchmarks. The Wikipedia Game format enables robust comparisons across techniques, languages, and domains. No model significantly outperformed humans, although the best models (GPT-o3 mini, GPT-4o, QwQ:32B, and DeepSeek-R1:70B) achieved comparable success. Performance and rankings varied across languages and topics, with implications for practitioners utilising these techniques.
