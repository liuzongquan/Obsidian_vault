---
title: "Do LLM agents still need to be told how to self-improve?\n\nA new paper from MIT CSAIL and the Univers..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 80
published: "2026-11-19T03:00:10+08:00"
link: "https://x.com/omarsar0/status/2123129152887046557"
tags: ["自改进Agent", "MIT CSAIL", "arXiv论文"]
---

# Do LLM agents still need to be told how to self-improve?

A new paper from MIT CSAIL and the Univers...

MIT CSAIL等论文测试冻结模型在仅有算力和工具时能否自建学习流程并迁移到隐藏机制游戏。

[阅读原文](https://x.com/omarsar0/status/2123129152887046557)

## 内容

Do LLM agents still need to be told how to self-improve?  
  
A new paper from MIT CSAIL and the University of Tübingen tests this directly.  
  
They give a frozen model a compute budget and simple tools. It can write practice games, watch another copy of itself play them, and edit that copy's prompt and skill files. It does not see real tasks or validation scores, and it is not told how to learn.  
  
Capable models built a working learning procedure on their own and improved on held-out games with hidden mechanics.  
  
Models from different families arrived at similar strategies. They wrote games at a calibrated difficulty, ran controlled A/B comparisons, built their own validation suites, and spent more effort on harder tasks. The text files they produced also improved play on external benchmarks with different horizons, mechanics, and 3D navigation.  
  
This matters for safety as well. Leaving out an explicit self-improvement loop does not stop a capable model from improving itself when it has the tools.  
  
[arxiv.org/abs/2611.23219](https://arxiv.org/abs/2611.23219)  
  
Chat with Paper: [academy.dair.ai/papers/do-llm-…](https://academy.dair.ai/papers/do-llm-agents-still-need-to-be-told-how-to-self-improve-2611.23219)

![Tweet Image](https://pbs.twimg.com/media/HXbetliaoAADFMR.jpg)

💬10🔄3❤️22👀2109📊15
