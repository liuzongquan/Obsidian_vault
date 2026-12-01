---
title: "When Should a Language Model Change Its Move? Paired Shot and Pass Decisions in Purdue Football Chess"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39702"
tags: ["Gemini 3.1 Flash-Lite", "棋类决策", "状态变化"]
---

# When Should a Language Model Change Its Move? Paired Shot and Pass Decisions in Purdue Football Chess

用精确引擎标注橄榄球棋局面，测试多个LLM在一步防守变化下是否应改变动作。

[阅读原文](https://arxiv.org/abs/2611.39702)

## 内容

arXiv:2611.39702v1 Announce Type: new
Abstract: Which changes in a game state should change an agent's action? We use an exact engine to label both sides of 60 shot pairs and 40 pass pairs in Purdue Football Chess. Each pair differs by a one-square defensive edit. Half require switching actions. Across 1,080 shot decisions, Gemini 3.1 Flash-Lite solved 12 of 60 pairs from coordinates and rules, Gemma 4 solved three, and GPT-OSS-20B exhausted its generation budget on every prompt without reply odds. A simple shot-line rule solved 52 pairs. Supplying Gemini with conditional scoring odds raised its score to 57 pairs. Gemini changed shots on 33 pairs in either condition, but the number of required switches on which it changed rose from 16 of 30 to 30 of 30. On the original pass bank, Gemini and a tackle-range rule each solved 38 of 40 pairs. On eight fresh pairs, the author solved seven and Gemini solved two. Gemini chose the knight on 13 of 16 boards although it was optimal on four. In a further 48 text decisions, we supplied the possible tackle outcomes and varied the reliability of a scout report. Gemini made all 12 predicted reversals, six with the knight protected and six with the rook protected. With tackle outcomes supplied, Gemini switched receivers when the stated reliability crossed the protected pass's fixed 0.75 retention probability. How the model derives tackle exposure from a board remains open. We also calculate the minimum expected loss when an observation hides the edited piece, giving a reference for future tests under limited visibility.
