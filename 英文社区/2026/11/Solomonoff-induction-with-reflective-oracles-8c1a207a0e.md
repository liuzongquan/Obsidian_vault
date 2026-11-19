---
title: "Solomonoff induction with reflective oracles"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-19T12:36:27+08:00"
link: "https://www.lesswrong.com/posts/nvrFYAwciyyj9T5ir/solomonoff-induction-with-reflective-oracles"
tags: ["Solomonoff归纳", "反射预言机", "AI对齐"]
---

# Solomonoff induction with reflective oracles

LessWrong同步的论文链接帖，介绍rOSI在序列预测与智能体基础理论上的性质。

[阅读原文](https://www.lesswrong.com/posts/nvrFYAwciyyj9T5ir/solomonoff-induction-with-reflective-oracles)

## 内容

Linkpost for <https://arxiv.org/html/2611.14454v1>

Our PIBBSS fellow Damini Kusum wrote an [excellent paper](https://arxiv.org/html/2611.14454v1) on prediction with reflective oracle Solomonoff Induction (rOSI).

Reflective oracles are best known for their game-theoretic applications, where they are often dismissed because "why would all players choose the same reflective oracle?"

It turns out that reflective oracles can also be used to construct a version of Solomonoff induction (called rOSI) with very nice sequence prediction properties - roughly speaking, it can learn to extract computable structure from (partly) uncomputable sequences. In fact, its properties are quite reminiscent of logical induction, but this paper is **much** shorter and more accessible. In this context, there is only one "player" to choose an oracle, which is just a fixed-point (though you can sort of consider the set of hypotheses entertained by that player as subplayers who share the oracle).

I think this paper is the clearest exposition of a very neat but previously obscure idea in agent foundations: self-reflection can overcome unrealizability.

  
  
[Discuss](https://www.lesswrong.com/posts/nvrFYAwciyyj9T5ir/solomonoff-induction-with-reflective-oracles#comments)
