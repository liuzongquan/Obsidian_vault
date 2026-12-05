---
title: "Current AIs beat you on benchmarks"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 65
published: "2026-12-05T10:35:17+08:00"
link: "https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks"
tags: ["基准测试", "AI安全", "智能爆炸"]
---

# Current AIs beat you on benchmarks

LessWrong文章认为当前AI已在多数基准上超越人类，基准不足以评估失控风险。

[阅读原文](https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks)

## 内容

Current AIs beat you on benchmarks.  
But trillions of copies of you running at 1000x speed may be capable of taking over.  
Therefore, I am skeptical of pacing proposals that rely on (rarely updated) benchmarks.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796434410/lexical_client_uploads/vjfmjwgvg1quxpodyimf.png)

*These are my personal views, they do not represent those of my employer.*

## AIs vs humans

AIs have been vastly superhuman at next-token prediction for a while. GPT-3 crushes all humans [by a significant margin](https://arxiv.org/pdf/2212.11281).

AIs are also starting to become superhuman at most things we can measure. To get an ECI comparable to GPT-6.2 Astra, you probably need to (like Astra):

* Solve some Erdős problems that had remained unsolved for decades
* Score among the best humans at programming contests
* Be decent at things AIs are not amazing at, like very big software projects and crushing long video games

But trillions of copies of you running at 1000x speed would likely be able to take over if deployed very widely. A mind having a high perplexity or a low ECI is not strong evidence it won't be capable of disempowering humanity.

(The comparison is not exactly fair because trillions of copies of you running at 1000x speed might actually be quite good at solving Erdős problems, but I think we are not that far from AIs that are actually superhuman on many benchmarks even when compared with that distributed+accelerated version of you. I don't think trillions of copies of me running at 1000x speed could solve a Millennium Prize problem in a month.)

## Breaking the correlation

One trivial way to get a dangerous AI that gets low benchmark performance this would be to sandbag or [game](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) the benchmarks.

But even without gaming I suspect benchmarks will likely fail us during the intelligence explosion. If evolution can find a training algorithm that results in a powerful mind that is extremely bad at next-token prediction and solving math problems without even trying to make us bad at those, I suspect AI-assisted humans motivated to find such algorithms will succeed at finding one that runs on GPUs once AIs get good enough at AI research.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796436233/lexical_client_uploads/h516acfootdjraevcniq.png)

Aren't some benchmarks hard to game? In some sense, some are, but they are hard to game in the wrong direction: being *really* good at next-token prediction probably makes you capable of taking over, but it's very hard to find benchmarks for which the opposite is true:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796436124/lexical_client_uploads/dmmqym9ii0n5sbidiahx.png)

## Pacing

Does it mean any capability-measurement-based pacing regime is doomed? Probably not: if a regulator learns about all the details of how you track progress internally, they can probably make some judgment calls about how fast your capabilities are going and whether your AIs are starting to be vastly superhuman at everything. But this means:

1. You may struggle to compare capabilities between AI companies unless there is enough diffusion that they end up pursuing the same parts of the tech tree;
2. You would likely need to heavily rely on the regulator's judgment even for rules as simple as "stop building smarter AIs if you don't meet [some trivial to verify condition]".

But there are pacing proposals that don't have this issue, like compute caps, deployment lags, or just banning all AI R&D.

For such pacing regimes, transparency about capabilities is still extremely useful to inform the regulator and the public, and the risk of breaking the correlation between danger and capability benchmarks will be lower if you don't make breaking this correlation the core priority of a few trillion-dollar companies.

  
  
[Discuss](https://www.lesswrong.com/posts/bzQccAwaqDvaTW8f9/current-ais-beat-you-on-benchmarks#comments)
