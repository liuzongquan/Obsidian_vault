---
title: "The Assistant Persona Differs Across Languages in Activation Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27504"
tags: ["助手人格", "激活空间", "多语言安全"]
---

# The Assistant Persona Differs Across Languages in Activation Space

在31种语言中提取Qwen3-32B助手人格方向，发现低资源语言人格表示显著偏移。

[阅读原文](https://arxiv.org/abs/2611.27504)

## 内容

arXiv:2611.27504v1 Announce Type: cross
Abstract: Large language models behave differently across languages, and are noticeably less safe in lower-resource languages. This gap is well established behaviorally, but not mechanistically. Directions in activation space, including the assistant persona direction, are almost always extracted from English and assumed to generalize across languages. We extract the assistant persona direction in 31 languages in Qwen3-32B, and find that the resulting axes differ substantially: their cosine similarity to the English axis ranges from 0.378 to 0.911. Moreover, each language's assistant persona direction and its magnitude are correlated with the language's resource level. We also find that the model's default assistant state is farther from the helpful assistant pole in lower-resource languages. Finally, steering against a language's own axis amplifies persona-based jailbreak more than steering against the English axis. These results indicate that the model does not carry a single assistant representation across languages. More broadly, the assistant persona may need to be an explicit target of multilingual alignment.
