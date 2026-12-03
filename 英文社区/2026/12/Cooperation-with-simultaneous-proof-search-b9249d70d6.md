---
title: "Cooperation with simultaneous proof search"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 66
published: "2026-12-03T15:52:10+08:00"
link: "https://www.lesswrong.com/posts/4Ehdscv6z9avpkmQy/cooperation-with-simultaneous-proof-search"
tags: ["证明搜索", "决策理论", "FairBot"]
---

# Cooperation with simultaneous proof search

文章用同步证明搜索构造决策理论机器人，给出可实现自合作的公平型bot定义。

[阅读原文](https://www.lesswrong.com/posts/4Ehdscv6z9avpkmQy/cooperation-with-simultaneous-proof-search)

## 内容

I've been trying to do decision theory based on simultaneous proof search.

Taking the prisoner's dilemma as an example, an agent is a program that takes the code of its opponent as input, and outputs either cooperation () or defection ().

It searches simultaneously for proofs it should cooperate or proofs it should defect:

```
def X(Y):
  for proof in PA:
    if proof proves {I should cooperate}:
      return C
    if proof proves {I should defect}:
      return D
```

If it finds neither, it runs forever, neither cooperating nor defecting.

What I like about simultaneous proof search is that if PA is inconsistent, then the result is indeterminate, in the sense that it depends on the search order.
This is in contrast to the modal agents from [the MIRI modal combat paper](https://arxiv.org/abs/1401.5577), [which cooperate if PA is inconsistent](https://www.lesswrong.com/posts/6885Zg4cZZc6YLhjf/the-problem-with-modal-agents-is-the-first-action).

What should "I should cooperate" and "I should defect" be?
The cooperation condition and the defection condition define the bot.

I'll show you how to define a "fair" bot which achieves self-cooperation.
It defects against an unconditional defector (DefectBot), but fails to exploit an unconditional cooperator (CooperateBot).
This is like a simultaneous search version of FairBot from the modal combat paper.

The cooperation condition is "there's a proof you cooperate".
Using modal logic notation, .

The defection condition is "your defection is proved before my defection".
This statement is about another simultaneous search.
It says that when we enumerate PA proofs, comes before .
In the notation of [the logic of ordering proofs](https://www.sciencedirect.com/science/article/pii/0003484379900172): .

I don't have a rationale for these statements, because I found them by brute force with a decision procedure for the logic.
I guess they make sense.
My cooperation condition involves your cooperation, my defection condition involves your defection.
But why do I need that extra box on your cooperation, and a comparison for defection?

[I played all the matches using a decider for the logic of proof order](https://github.com/transhumanist-atom-understander/fairbot-simultaneous-search), or rather for , its version without reflection: what is true in the standard model, the logic , then follows by stripping the boxes off the conclusion.
I'll show you the arguments that work in .
By an "argument" I mean a material conditional which is a theorem of .
So the premises are assumed to be true and provable, as the definitions of the bots are.

To make the notation more concise, let mean , mean , mean , and mean .
means .

FairBot vs CooperateBot:

₁₂₂₁₁₂₁₂₂₂₁

FairBot vs DefectBot:

₁₂₂₁₁₂₁₂₂₂₁

For FairBot vs FairBot my decider timed out, but Claude found a lemma:

₁₂₂₁₁₂₁₂₂₁₁₂₂₁₂₁₁₂₁₂

This means that in Peano arithmetic plus consistency, double-boxed cooperation implies cooperation.

We also have trivial lemmas, from a rule of that a comparison implies its provability, that cooperation implies provable cooperation, so from there we can make an argument with Löb's theorem:

₁₂₁₂₁₁₂₂₁

That proves cooperation with itself.

  
  
[Discuss](https://www.lesswrong.com/posts/4Ehdscv6z9avpkmQy/cooperation-with-simultaneous-proof-search#comments)
