---
title: "NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026"
source: "Latent Space"
category: "学术研究"
score: 75
published: "2026-12-06T13:37:01+08:00"
link: "https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/"
tags: ["NeurIPS 2026", "alphaXiv", "论文盘点"]
---

# NeurIPS 2026 Preview: alphaXiv’s Top 100 Papers of 2026

Latent Space 与 alphaXiv 团队盘点 2026 年 NeurIPS 百篇论文，涉及递归语言模型、自蒸馏与推理加速等方向。

[阅读原文](https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/)

## 内容

*What we’re reading from a year of recursive agents, self-distillation, and faster inference.*

At [NeurIPS last year](https://www.youtube.com/watch?v=T0mZJjl_dsA), we talked with the alphaXiv team about finding good papers and making it easier to try the work behind them. For NeurIPS in Sydney this year, we caught up with **Rehaan Ahmad, Daniel Kim, and Lino Le Van** to ask what they’d actually go back and read from 2026.

The team started with readership on alphaXiv, then asked researchers what the numbers had missed. For the conference program, browse [alphaXiv’s NeurIPS 2026 paper index](https://www.alphaxiv.org/conferences/neurips/2026).

We started with everyone’s picks. Rehaan chose [Finetuning with Sampling](https://arxiv.org/abs/2610.02140), a fresh look at how far supervised fine-tuning can go. Lino picked [LeJEPA](https://arxiv.org/abs/2511.08544) for its approach to learning representations. Daniel picked [Recursive Language Models](https://arxiv.org/abs/2512.24601), which lets a model inspect long inputs with code. swyx had the same pick. Vibhu chose [MiMo-V2.6](https://arxiv.org/abs/2610.11959) for its multi-teacher distillation and the team’s public look at a large RL run.

**In this episode**

* Recursive Language Models and long inputs
* Finetuning with Sampling and how to choose training examples
* Diffusion drafting in DFlash and load-aware verification in DSpark
* Looped transformers and when to stop reasoning
* DeepSeek-V4.1-Flash and smaller KV caches
* The Dead Salmons test for interpretability methods
* One-pass generation and continuous latent diffusion
* Fast-WAM’s towel-folding experiment
* OpenResearch for running and tracking experiments

**Paper highlights from the episode**

We went through alphaXiv’s list category by category and talked about what stood out. A few are highlighted below.

**Agents**

Daniel’s **Recursive Language Models** pick lets a model break up a long prompt and spend more compute on the hard parts. [Recursive Language Models](https://arxiv.org/abs/2512.24601)

**Post-training**

Rehaan’s **Finetuning with Sampling** pick asks how far supervised fine-tuning can go when expert examples are reshaped to be closer to what the model would produce on its own. [Finetuning with Sampling](https://arxiv.org/abs/2610.02140)

**Inference**

Rehaan pairs **DFlash**, which uses diffusion to draft tokens, with **DSpark**, which adjusts how much to verify as the server gets busy. [DFlash](https://arxiv.org/abs/2602.06036) · [DSpark](https://arxiv.org/abs/2607.05147)

**Architectures**

Rehaan singles out two looped-transformer papers. **Fixed-Point Reasoners** explores when to stop looping, and **How Much Is One Recurrence Worth?** asks how much capacity you gain by reusing a layer. [Fixed-Point Reasoners](https://arxiv.org/abs/2606.18206) · [How Much Is One Recurrence Worth?](https://arxiv.org/abs/2604.21106)

**Open models**

Lino thought **DeepSeek-V4.1-Flash** deserved a major version bump, pointing to the causal encoder–decoder and the much smaller KV cache. [DeepSeek-V4.1-Flash](https://arxiv.org/abs/2609.19969)

**Interpretability and safety**

Lino’s **Dead Salmons** pick asks whether interpretability methods still find convincing patterns in an untrained network. **Mind Viruses** asks which ideas stick and spread when agents share memory. [The Dead Salmons of AI Interpretability](https://arxiv.org/abs/2512.18792) · [Mind Viruses](https://arxiv.org/abs/2608.10218)

**Diffusion and flow**

swyx highlights **Continuous Latent Diffusion Language Model** for planning text in a continuous representation. Lino picks **Generative Modeling via Drifting**, which moves work into training so the generator can sample in one pass. [Continuous Latent Diffusion Language Model](https://arxiv.org/abs/2605.06548) · [Generative Modeling via Drifting](https://arxiv.org/abs/2602.04770)

**Robotics and world models**

Rehaan singles out **π₀.₇** for transfer across robot tasks. Lino uses **Fast-WAM**’s towel-folding experiment to explain why video helps during training even when the robot skips generating future frames while acting. [π₀.₇](https://arxiv.org/abs/2604.15483) · [Fast-WAM](https://arxiv.org/abs/2603.16666)

We close with what the team is building next for people who want to run and track their own experiments. [OpenResearch](https://github.com/alphaXiv/OpenResearch)

**From the pod and Paper Club**

We’ve covered a few of the same papers and benchmarks on the [Latent Space pod](https://www.youtube.com/@LatentSpacePod) and at [Paper Club](https://www.youtube.com/channel/UCvi5jNRoRVm436TVAXet1kQ).

* **On the pod.** [Recursive Language Models with coauthor Alex Zhang](https://latent.space/p/rlm/) · [Terminal-Bench with creators Alex Shaw and Mike Merrill](https://www.youtube.com/watch?v=rTuU8FUlIvY) · [ARC-AGI-3 preview with ARC Prize’s Greg Kamradt](https://www.youtube.com/watch?v=3vFu79ccDcc)
* **At Paper Club.** [Recursive Language Models](https://www.youtube.com/watch?v=gwYW4L9x6ig) · [Reinforcement Learning via Self-Distillation](https://www.youtube.com/watch?v=CrJp0sd6IGI) · [Self-Distilled Reasoner in Everything Distillation](https://www.youtube.com/watch?v=GCU04R2aomA&t=70s) · [DeepSeek-V4 launch discussion](https://www.youtube.com/watch?v=TJxziFGc3HA)

**Chapters**

00:00 Cold open  
00:22 Welcome, intros & 2026 top picks  
02:19 The paper deluge & Top 100 methodology  
14:30 Agents, Recursive Language Models & alphaXiv profiles  
21:52 Reasoning, self-distillation & Finetuning with Sampling  
37:59 Inference, kernel agents & diffusion drafters  
49:53 Architectures: looped transformers, mHC & Mamba-3  
54:25 Open models: DeepSeek-V4.1-Flash & Xiaomi MiMo-V2.6  
59:00 Interpretability & safety: Dead Salmons to Mind Viruses  
1:06:25 Diffusion & flow models: Cola DLM & Drifting  
1:12:03 Robotics & world models: π₀.₇, Fast-WAM & Dyna  
1:20:46 OpenResearch, Society of AI Scientists & wrap
