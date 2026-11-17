---
title: "Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19439"
tags: ["乌拉尔语系", "MCP", "机器翻译"]
---

# Do Rule-Based Tools Help LLMs Translate Endangered Uralic Languages in the Prompt or over MCP?

论文评估将有限状态分析器等规则工具放入提示或通过MCP调用对四种濒危乌拉尔语翻译的影响，词典带来主要增益。

[阅读原文](https://arxiv.org/abs/2611.19439)

## 内容

arXiv:2611.19439v1 Announce Type: new
Abstract: Komi-Zyrian, Moksha, Erzya and Udmurt have mature rule-based resources, among them finite-state analysers, constraint grammars and bilingual dictionaries, which language models do not use. We ask whether giving a model access to these resources improves machine translation from the four languages into English, and whether it matters how the access is provided: as analyses computed in advance and written into the prompt, or as tools that the model calls itself through the Model Context Protocol (MCP). We evaluate manually: an expert linguist read every English output of the strongest model under three conditions, 816 sentences in all, accepted or rejected each one, and named the main error in every rejected translation. With the analyses in the prompt, the number of accepted translations rises from 13 to 43 out of 272; with the tools attached it rises to 55. The gain comes from the bilingual dictionary. For Udmurt, whose dictionary has no English side, the prompt-based condition brings no gain at all, while for the other three languages an English gloss reaches the prompt for 74 to 80% of the source words. Tool calling is also much harder to get working than prompt injection. Of 31 open-weight models, 14 never call a tool, 11 of them because they cannot produce a usable call, and half of the calls that are made name a language the toolkit does not support. We release the data set, every model output and all tool-call logs.
