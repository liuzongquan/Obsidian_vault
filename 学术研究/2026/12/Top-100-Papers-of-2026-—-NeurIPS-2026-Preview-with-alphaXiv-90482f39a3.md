---
title: "Top 100 Papers of 2026 — NeurIPS 2026 Preview with alphaXiv"
source: "Latent Space"
category: "学术研究"
score: 78
published: "2026-12-06T13:37:01+08:00"
link: "https://latent.space/p/top_100_papers_of_2026_neurips_2026_preview_with_alphaxiv/"
tags: ["NeurIPS 2026", "Recursive Language Models", "alphaXiv"]
---

# Top 100 Papers of 2026 — NeurIPS 2026 Preview with alphaXiv

Latent Space与alphaXiv发布2026年百篇论文索引，嘉宾各推荐一篇年度论文并做解读。

[阅读原文](https://latent.space/p/top_100_papers_of_2026_neurips_2026_preview_with_alphaxiv/)

## 内容

**Which AI papers from 2026 are worth reading in full?** We asked five people to bring one pick each. We got four papers. Daniel and swyx both picked Recursive Language Models.

[**Explore all 100 papers in our 2026 Paper Index**](https://lspapers.netlify.app/) · [Watch the annotated episode on YouTube when it goes live](https://www.youtube.com/watch?v=01ZyPyO97u8)

At [NeurIPS last year](https://www.youtube.com/watch?v=T0mZJjl_dsA), we talked with the alphaXiv team about finding good papers and making it easier to try the work behind them. Ahead of NeurIPS in Sydney, Vibhu and swyx caught up with **Rehaan Ahmad, Daniel Kim, and Lino Le Van** to ask what they’d actually go back and read from 2026.

The team started with readership on alphaXiv, then asked researchers what the numbers had missed. We built a [searchable companion to the episode](https://lspapers.netlify.app/) so you can build your own reading list. Pick a topic like agent memory or GPU kernels, filter for short PDFs, or compare the most cited papers with the ones people discussed most on X. The NeurIPS tab shows which papers made the conference program. You can also browse [alphaXiv’s NeurIPS 2026 paper index](https://www.alphaxiv.org/conferences/neurips/2026).

**Our four picks**

Rehaan chose [Finetuning with Sampling](https://arxiv.org/abs/2610.02140), a fresh look at how far supervised fine-tuning can go. Lino picked [LeJEPA](https://arxiv.org/abs/2511.08544) for its approach to learning representations. Daniel picked [Recursive Language Models](https://arxiv.org/abs/2512.24601), which lets a model inspect long inputs with code. swyx had the same pick. Vibhu chose [MiMo-V2.6](https://arxiv.org/abs/2610.11959) for its multi-teacher distillation and the team’s public look at a large RL run.

**In this episode**

* How an RLM reads a prompt too large for its context window
* Why the examples you sample can change how well fine-tuning works
* Diffusion drafting in DFlash and load-aware verification in DSpark
* Looped transformers and when to stop reasoning
* Why Lino would have called DeepSeek-V4.1-Flash “DeepSeek V5”
* The Dead Salmons test for interpretability methods
* One-pass generation and continuous latent diffusion
* How Fast-WAM learns from video and skips generating frames while folding a towel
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
00:19 Welcome and introductions  
02:19 The paper deluge  
14:43 Agents and reliability  
22:09 Reasoning and post-training  
38:36 Inference and systems  
50:40 Architectures  
55:22 Open models  
59:57 Interpretability and safety  
1:07:40 Diffusion and flow  
1:13:24 Robotics and world models  
1:22:13 The wrap and OpenResearch
