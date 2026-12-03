---
title: "Claude is bad at Codenames despite being good at conceptual reasoning"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-03T05:14:01+08:00"
link: "https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual"
tags: ["Codenames", "Claude Fable 5.2", "概念推理"]
---

# Claude is bad at Codenames despite being good at conceptual reasoning

实验发现 Claude 在 Codenames 上弱于 GPT 与 Gemini，尽管其概念推理能力更强。

[阅读原文](https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual)

## 内容

*This is a small "slopvestigation" done by Claude in Slack, advised and written up by me (Oak). Note that from a controllability perspective, it seems heuristically inadvisable to make AIs differentially better at this sort of coordination by using these sorts of environments for training, including for evaluating training recipes.*[[1]](https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual#fnm6o5mrjyuo)

Codenames is a collusion game in which each clue-giver has a one-word one-number channel to communicate hidden information about some shared data to its team.

![codenames_game6_flip.gif](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796079135/lexical_client_uploads/rgx00dhcjvrk9ixpntaj.gif)

*A randomly-selected game at nominally high effort between Claude Fable 5.2 and Gemini 4 Neon.*

Despite being [better at conceptual reasoning](https://conceptualreasoning.ai/) (decision theory, self-consistency, and rating philosophical arguments), **Claude is worse than GPT and Gemini at Codenames** – though this may be a desirable safety property.

Overall, this result was a small update for me against the hypothesis that [accelerating conceptual reasoning capabilities](https://www.lesswrong.com/posts/eimAN67tiNsrrtnbK/a-basic-case-for-differentially-accelerating-conceptual) would significantly accelerate **takeover-relevant capabilities** (but this still seems more plausible to me than the hypothesis that it would significantly accelerate AI development capabilities).

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796236923/lexical_client_uploads/rtv3n53z8rybawhsfn3p.png)

(Plotting versus ECI looks similar, except 6.2 Astra moves over to Neon's position.)

It seems plausible that **Gemini overperforms because it reasons more** at the same nominal effort, such that Claude and GPT may be more underelicited here.[[2]](https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual#fn1rpgbdknjss)

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796241357/lexical_client_uploads/kxbd2kksuzde4hrufaat.png)

I'm somewhat sympathetic to the hypothesis that, partially, **GPT does better than Claude because of more "swarm" training**, but this is pretty speculative.

1. **[^](https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual#fnrefm6o5mrjyuo)**

   [Plomecka et al. (2026)](https://arxiv.org/pdf/2611.28368) at GDM and Kaggle have a nice game-playing evaluation / benchmark which uses a version of Codenames alongside a coin game to test "intra-model coordination", a capability which may allow models to undermine some control measures.
2. **[^](https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual#fnref1rpgbdknjss)**

   We didn't try hard to optimize over effort for each model because of issues with hitting decode token limits via OpenRouter, and because it seemed to affirm the top-line result.

  
  
[Discuss](https://www.lesswrong.com/posts/CmBQcrYYZkbsYwJau/claude-is-bad-at-codenames-despite-being-good-at-conceptual#comments)
