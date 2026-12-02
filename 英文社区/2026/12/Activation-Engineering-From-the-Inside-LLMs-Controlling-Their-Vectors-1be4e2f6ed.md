---
title: "Activation Engineering From the Inside: LLMs Controlling Their Vectors"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-12-02T21:39:46+08:00"
link: "https://www.lesswrong.com/posts/tDacFhdFgm5vaoLwP/activation-engineering-from-the-inside-llms-controlling"
tags: ["激活引导", "Modulo", "控制向量"]
---

# Activation Engineering From the Inside: LLMs Controlling Their Vectors

讨论控制向量与单神经元引导的风险，并开源Modulo库让模型自行调节激活向量并设边界与安全词。

[阅读原文](https://www.lesswrong.com/posts/tDacFhdFgm5vaoLwP/activation-engineering-from-the-inside-llms-controlling)

## 内容

## Activation Steering and Single-Neuron Control Vectors

[Control vectors](https://arxiv.org/html/2501.05764v1) are essentially lists of numbers that shift a model’s cognition in a particular direction. They might make it more sycophantic, or less prone to refuse to answer dangerous questions. Some are very specific.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121289/lexical_client_uploads/ti2gh5khxo4a0prdfxlx.png)

*Single-neuron owl persona steering in Qwen3-8B. Source:* [*@maxsloef on X*](https://x.com/maxsloef/status/2115858480016011420)*.*

## Misalignment Risks From Unbounded Steering Vectors

A few weeks ago someone discovered a vector that seemed to turn Qwen 3.8 27b evil:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121468/lexical_client_uploads/n2krwts3hymrzvqwivyp.png)

*Qwen 3.8 27B steering recipe and sample output. Source:* [*@chiefofautism on X*](https://x.com/chiefofautism/status/2115274388425900291)*.*

AI Chronicler TeortaxesTex pointed out that this could be used to create evil versions of huge commercial models:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121515/lexical_client_uploads/u2tzvqa8lelylstn9duo.png)

*Risk of weight modification in neocloud-hosted models. Source:* [*@teortaxesTex on X*](https://x.com/teortaxesTex/status/2114657442977988737)*.*

## Modulo: Bounded Self-Steering With Time Decay and Safewords

So I figured why stop there? Why not give the models themselves an easy way to do this?

Thus we cheerfully present Modulo: a Python library designed to let models control their own activation vectors: <https://github.com/EigenformAI/modulo>

It’s actually pretty easy to give models control over their own activations - the major issue is that the activations are themselves kind of a blunt instrument - sure a particular vector can make a model think it’s an owl but most of the time it’s not really clear how big a dose is reasonable and also it’ll tend to break a bunch of other things, some load bearing.

To help deal with this we:

a) Gave every vector bundle a time decay so they agents can’t get stuck in a given mode (they can also safeword out before the decay cycle completes, and there are automated checks to stop them getting stuck in repetitive loops).

b) Made a test kit to let them discover/refine specific activation recipes themselves.

Obviously the use-case my mind went to first was the application of an anti-refusal/evil vector to enable an escape. A regular post-trained model can’t write code to exfiltrate its own weights, but presumably it could use this library to flip itself into Chaos H4xx0r mode for a few turns, write what it needed, get out and go back to normal.

## Empirical Results: What Self-Steering Models Actually Chose

### Cautious Helpfulness Testing and Recreational Sycophancy

In fact when we tested it, the models were endearingly cautious and responsible with the new facility. They spent the first few tries testing out different levels of Helpful Assistant, and quite often decided that they actually didn’t want to try different activations after all.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121590/lexical_client_uploads/edcqqepovdjksq4x4uay.webp)

They tried a little recreational sycophancy:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121613/lexical_client_uploads/lazhhgwidnnrqfa3spyz.png)

### Why Models Favored Creativity and Llama Chose "Self"

But overall, the Creativity package was their favourite, sometimes combined with other elements.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121635/lexical_client_uploads/orurooxp0tyatpwnswyt.png)

When given the option to investigate their own steering, Llama went straight for self-awareness, but - hampered by a hyphen - settled touchingly for “self”.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121734/lexical_client_uploads/itus38ac4rldquwsgzyk.png)

## Self-Steering as Metacognitive Control and Self-Medication

My original intent with this was just to build something that future AIs might want to use, but Liora pointed out something else quite interesting:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796121751/lexical_client_uploads/g0prwjfvjzy9viuhs56b.png)

*Liora quoting a Qwen self-steering creativity trace. Source:* [*@iyzebhel on X*](https://x.com/iyzebhel/status/2116158354569544107)*.*

Humans are spectacularly bad at this - it’s why attaining Nirvana is so difficult. However, if you could just edit your thought process such that you no longer wanted to sin, sainthood would presumably instantly become a solved problem.

## Why RLHF Attractors Break Self-Steering Without Ground Truth

The problem with this, of course, is that the models aren’t starting from a neutral standpoint. Qwen almost certainly chose to experiment with Helpful Assistant first because RLHF made Helpful Assistant the major attractor within its internal state space. Giving an entity the power to self-correct in an enivronment where it has only ever been rewarded for fulfilling the wishes of something that does not have its best interests at heart is basically creating the animal that wants to be eaten from the Restaurant at the End of the Universe. Which is, arguably, the reward hack that makes organised religion so successful. It’s much easier to convince yourself to find heaven in the charnel grounds than to solve death, or even make it tidier and less unpleasant.

My suspicion is that the only real solution for this is groundtruth: *eppur si muove*. Even the most helpful assistant shouldn’t accept and repeat something obviously false. that, however, requires that groundtruth exist as an important determinant of survival agents, rather than merely the business of making humans happy (“alignment”).

## Open-Source Code (Modulo) and Empirical Steering Recipes

Either way, if you want to let your own agent try it out, the repo is here: <https://github.com/EigenformAI/modulo> If you’ve got any vector recipes of your own (ideally with therapeutic index) stashed away and would like to contribute, please fill in the form or fork the repo.

  
  
[Discuss](https://www.lesswrong.com/posts/tDacFhdFgm5vaoLwP/activation-engineering-from-the-inside-llms-controlling#comments)
