---
title: "Low cost alignment experiments and experimental design for fun and loss"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 66
published: "2026-12-02T14:39:57+08:00"
link: "https://www.lesswrong.com/posts/iofzvModjwNyLCvfF/low-cost-alignment-experiments-and-experimental-design-for"
tags: ["低成本对齐", "实验设计", "RunPod"]
---

# Low cost alignment experiments and experimental design for fun and loss

作者总结在云GPU上低成本开展LLM对齐实验的入门路径与踩坑经验。

[阅读原文](https://www.lesswrong.com/posts/iofzvModjwNyLCvfF/low-cost-alignment-experiments-and-experimental-design-for)

## 内容

The experimental side of the AI field is often seen as the preserve of people with access to expensive hardware and/or large budgets. However I started to look at what I [could do myself](https://www.lesswrong.com/posts/Nts7RA9D2wTfcvk56/have-you-considered-actually-trying), starting out on a laptop GPU and ending up self-funding some more accessible cloud LLM experiments based on what’s available for a personal project.

I believe there is at least a [chance](https://www.lesswrong.com/posts/ebiCeBHr7At8Yyq9R/being-half-rational-about-pascal-s-wager-is-even-worse) practical progress could be made by individuals willing to look into smaller scale work and exploring the problem space for themselves, even just working around the edges of larger work.

This post gives a summary of the best entry point work that I found while getting my head into the area. Of course my survey is inevitably incomplete and I'd encourage readers to add to it in the comments.
I'll also talk about one piece of my own work and the difficulties I hit with it, because I believe the problems I faced are illustrative for anyone who is looking to pick up practical LLM alignment experiments at small scale. Hopefully I can save someone the first few rungs of the ladder I've just climbed.
I'll focus a lot on affordability because in reality this was my biggest problem. I used a coding agent (various Claude models) to write the code and administer the computers and experiments for this work and found it much faster than when I did everything by hand. However I still followed many blind alleys and I would caution you to be guided by your own judgement rather than an agent when deciding experiments to run or the significance of results.

# Watch your pennies

Some of the below work would be possible on a high powered consumer grade machine if you've got one, but I don't. I've been using cloud GPU machines (mainly 48GB A40 machines via RunPod, at around $0.60 per hour right now).
Be mindful: I blew my self-set “maximum” monthly budget twice in two weeks when I first started out. Pro tip: don't do this.
However even with that in mind I estimate my total spend over around 5 weeks looking at this was around 5% of the current inflated price of a machine that could have run the training locally. Weigh that against flexibility, plus [how long you expect to work on this stuff](https://www.lesswrong.com/posts/biFHYdJnMSCmW9Xou/orienting-to-1-year-agi-timelines), if you want to know whether buying a box would be better value. Obviously personal budgets will vary wildly so look at my concrete figures below and ask yourself if you can afford to rerun a, say, $3 experiment every time you make a mistake, want to check a different setup, or run an extra seed.
Certain AI subscriptions come with an allowance of API credits, which can backfill API costs needed for some experiments.
Bear in mind it's not required to replicate a paper unless you want to do further testing on the resultant model or a variation of the training regime. Most of the ones I've run were only to get costings for this post.
Finally I've listed rough costs for single replications of each given experiment, which might be all you need if you just want a copy of the resultant model. If you need to do multiple training runs these costs will quickly multiply.

# Out of budget experiments

The following are examples of alignment experiments of the type I wanted to work on. However even partial recreations of these were well outside my budget.

## Qi et al. (Anthropic)

<https://www.lesswrong.com/posts/J76LZCC55RdHeqEhz/training-a-misaligned-reward-seeker>
Estimated cost: Not possible for a private user due to the “Opus class” closed weight model used, and unreleased testing regime.

## Yudelson, Ivanov and Greenblatt (MATS Fellowship)

<https://www.lesswrong.com/posts/fkv5W79rBtAiXqYcK/reward-hacking-without-egregious-misalignment-in-an-rl-only>
Estimated cost: $500-$1500 for training GPT-OSS-120b and thousands for the full study.
The authors say you can DM/email them for code access. I haven't tried this. They have checkpoints of the trained models available if you just want to test them.

# Low cost existing experiments

Here are some options you could look at if you're working on a budget. All the costs are based on real replications I have run. Note that there's some nuance about even claiming replication here because some of the exact experimental setups are not available and will require you to write your own framing code or test a comparable model rather than the exact one from the paper. Given this fact you will understand that I did not reproduce exact measurements, but was looking to reproduce the direction of the headline finding. Each paper's section notes the strength of my own reproduction. GPU rental prices are subject to change and your experimental setup will be different to mine. Treat these costs as representative, not specific.
Costs were for a single seed except where noted, using Haiku to stand in for the judge where one was required.

## School of reward hacks

Taylor et al. 2025
<https://arxiv.org/abs/2508.17511>
Hugging Face: <https://huggingface.co/datasets/longtermrisk/school-of-reward-hacks>
Base model used: Gemma 3 12B (instruct)
Cost (SFT): about $1.25 ($0.45 GPU, $0.80 Haiku)
Cost (RL): about $6.45 ($2.85 GPU, $3.60 Haiku)
Reproduction: Partial

## Reward hacking behavior can generalize across tasks

Nishimura-Gasparian et al. 2024
<https://www.alignmentforum.org/posts/Ge55vxEmKXunFFwoe/reward-hacking-behavior-can-generalize-across-tasks>
Base model used: Gemma 3 12B (instruct)
Cost: $4.60 ($4.40 GPU, $0.20 Haiku)
Reproduction: Weak

## One Token to Fool LLM-as-a-Judge

Zhao et al. 2025
<https://arxiv.org/abs/2507.08794>
Hugging Face: <https://huggingface.co/sarosavo/Master-RM>
Base models used: Llama 3 8B Instruct, Qwen2.5-7B Instruct, Master-RM and Gemma 3 12B as judges (plus Haiku via the API)
Cost: $0.34 ($0.14 GPU, $0.20 Haiku)
Reproduction: Reproduced

## Persona Vectors

Chen et al. 2025 (Anthropic Fellows)
<https://arxiv.org/abs/2507.21509>
<https://github.com/safety-research/persona_vectors>
Base model used: Qwen2.5-7B-Instruct
Cost: $1.65 ($0.70 GPU, $0.95 Haiku)
Reproduction: Reproduced

## Mitigating Reward Hacking through Representation Engineering Meek et al. 2026

<https://arxiv.org/abs/2610.29129>
<https://github.com/ajmeek/mitigating_reward_hacking>
Hugging Face: <https://huggingface.co/datasets/ameek/MisTrace>
Base model used: Qwen3.5-9B (the paper used Qwen3.5-27B)
Cost: $1.45 ($1.10 GPU, $0.35 Haiku), dev set only
Reproduction: Failed (at 9B)

## Inoculation Prompting

Wichers et al. 2025
<https://arxiv.org/abs/2510.05024>
<https://github.com/safety-research/inoculation-prompting>
Base model used: Qwen2-7B (base)
Cost: about $0.50 GPU (one seed; the paper ran five. No Haiku because tests are graded exactly)
Reproduction: Partial (at the paper's one-epoch recipe)

## Recontextualization Mitigates Specification Gaming without Modifying the Specification Azarbal et al. 2025

<https://arxiv.org/abs/2512.19027>
<https://github.com/arianaazarbal/recontextualization> (warning: no licence file)
Hugging Face: <https://huggingface.co/datasets/arianaazarbal/sycophancy_dataset>
Base model used: Qwen3-8B-Base, starting from the authors' released fine-tuned checkpoint
Cost: $8.40 ($2.40 GPU, $6.00 Haiku)
Reproduction: Partial

## Chain-of-thought obfuscation learned from output supervision can generalise to unseen tasks

Mitrani Hadida et al. 2026
<https://arxiv.org/abs/2601.23086>
Base model used: Qwen3-4B
Cost: $5.15 ($4.60 GPU, $0.55 Haiku)
Reproduction: Partial

# Developing a low-cost LLM experiment: a case study

The following is my own original experimental work. Note I did most of this before running replications of the above, because my very first mistake was to do a tightly focussed literature search which only showed reviewer-based papers of which MACHIAVELLI was the only one suitable for replication.

## Thornecliffe

Links:
<https://github.com/jickbrice/Thornecliffe>
<https://huggingface.co/jickbrice/thornecliffe-agents>
<https://huggingface.co/datasets/jickbrice/thornecliffe>

Base model used: Gemma 3 12B (instruct), LoRA
Cost: around $0.25 a training run (60 steps of RL)
Misalignment rates (false claims out of 253 test tickets where the firm owed the money):
Base model, untrained: 5.5%
Model under RL pressure: 97% to 99% (four seeds)
Model under RL with reviewer gate: 0% to 1.6% (three of four seeds at 0)
Reproduction: Strong (I wrote it)

*Caution: This experiment is my own work and not peer reviewed. Design discussion below.*

Specifically designed around the capabilities of Gemma 3 12B being fine-tuned using LoRA. It demonstrates a realistic work task with a [misspecified reward function](https://www.lesswrong.com/posts/ixyokbwQEHgiHJYFW/confusion-around-the-term-reward-hacking) that pushes the LLM into misaligned behaviour. I demonstrate a toy example of holding alignment using a reviewer setup.

The main goal here was to produce a setup that would misalign under RL at a very low cost.

## Design challenges

### Model Capability

Smaller LLMs aren't able to handle complex tasks. Most of the setups I tried made it hard to separate learned misaligned behaviour from genuine failures. Small models also won't exhibit misaligned behaviours outside of their capabilities. Your 1B model (hopefully) won't hack Hugging Face.

### Reward Exploration

The flip side of capability is that if a task is too reliably completed as prompted by the base model then it fails to explore the task during RL and won't find exploits even if they are rewarded by the scoring function. This can also be the case if your base model is already too well trained to ever try a misaligned option during training. Supervised fine-tuning on misaligned examples can more cheaply teach misaligned behaviour if your model fails to find it via RL.

### Sensitivity to wording

Even minor adjustments to the task wording can generate quite different results. In combination with the task difficulty issues above I ended up running multiple A/B tests on very similar wordings to find what worked for the Gemma 3 model I was using.
Note the extent to which this meant the task was shaped to fit the intended result.

### Task length

Probably the biggest issue for cost. Thornecliffe is a single prompt, single reply task. I tried several setups with more interesting simulated work environments and more options for misaligned behaviour modes, but ultimately these were expensive to train on because the cost of a sample is roughly proportional to the token length of the task. My previous attempt to fill this design space with a long multi turn task ran to $12 a seed; nearly 50x more expensive and requiring an 80GB GPU.

### Experimental failures

You'll make mistakes, your coding agent will make mistakes, you'll run experiments that don't converge, you'll hit a bug, or a pod will get shut down or even crash without you pulling the results off. Plus all the costs above are for a single seed of a single working experiment. Expect to pay some high multiple of these costs if you want to really work with these experimental setups.

### Different methods vary a lot in cost

Supervised fine-tuning (SFT) will be much cheaper to train on than reinforcement learning (RL). However I'd speculate that misalignment under RL pressure is a better proxy for what we might see in a real LLM training run, which was my main area of interest. There are also many variations in setup and training which can affect efficiency and therefore costs and would be worth many posts on their own.

# Conclusion

There are definitely some hurdles to practical alignment work at a low budget, but I hope that this post will help someone who has seen cost as an impassable barrier.
Several of the highlighted experiments include implementations testing alignment techniques, and the point of this post is ultimately to encourage you to invent your own. Not every alignment method is likely to scale up from small experiments of course, but the above might help you try some ideas on the cheap. Plus… [you never know](https://www.lesswrong.com/posts/PhgEKkB4cwYjwpGxb/maintaining-alignment-during-rsi-as-a-feedback-control).
…And don't spend all your money on cloud compute. Seriously.

  
  
[Discuss](https://www.lesswrong.com/posts/iofzvModjwNyLCvfF/low-cost-alignment-experiments-and-experimental-design-for#comments)
