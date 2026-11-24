---
title: "Weird Neurons Mimic Weird Data"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-11-24T16:52:37+08:00"
link: "https://www.lesswrong.com/posts/wBTaEGxNTGAHxCcbD/weird-neurons-mimic-weird-data"
tags: ["writer neurons", "Olmo 3 7B", "预训练数据"]
---

# Weird Neurons Mimic Weird Data

研究在Olmo 3 7B中用预训练稀有数据定位1435个“writer神经元”，激活后复现特定阴谋论、文本怪癖等行为。

[阅读原文](https://www.lesswrong.com/posts/wBTaEGxNTGAHxCcbD/weird-neurons-mimic-weird-data)

## 内容

**TL;DR:**

* Recent work shows that, for many models, there are a large number of neurons that appear to induce strange personas or content when steered.
* We extend this work by using a data-driven approach to find individual neurons in Olmo 3 7B, leveraging odd and rare data we’ve identified in pretraining. This approach finds neurons that, when steered, produce strange behaviors matching the data. We term these **writer neurons.**
* We identify **1,435 writer neurons** that can be connected to pretraining data. These writer neurons span things like specific conspiratorial beliefs (the FDA hiding natural cancer cures), unique tics in text (explaining what everything is named after), and coherent genres (video game spell descriptions with damage and debuffs).
* We find that behaviors and beliefs from **single websites in pretraining data** have their own writer neurons. These are links, not causal claims, but studying this link from data to structure is a step toward understanding rare and unexpected model behaviors.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/63698874c7c185acbff56803aaff737baef89d7368557da98d867f11a6c0ed5e/brfftwauuhpnpca45fwk)

*Layer 6, neuron 9077, ranked 1st of 352,256 neurons by gradient and by zeroing (3rd by activation) on health-conspiracy (NaturalNews) pretraining pages. Steered in Olmo 3 7B Instruct, it answers an ordinary question in the same voice.*

## Introduction

Model behavior is ultimately shaped by the data it’s trained on. [Alignment work on some level is all done through data](https://arxiv.org/abs/2502.05475); we shape training distributions to indirectly train in behaviors. With this view, it seems likely many weird, unwanted behaviors originate from weird, unwanted parts of the training distribution. Thus, the right place to start in aligning model behavior might be studying how data directly shapes the internal structure of models. We do that here by looking at the connection between weird parts of Olmo 3’s training data and corresponding neurons that, when steered, elicit similar behaviors. Weird data has the added benefit that these behaviors are so distinctive that they give a natural, legible link between data and behavior.

Studying models at the neuron level is a long standing goal of mechanistic interpretability research, as they represent the most fundamental unit of a model. Previously, it was thought that this was largely impossible with [results from OpenAI](https://openaipublic.blob.core.windows.net/neuron-explainer/paper/index.html) saying that as few as 1.7% of GPT-2 XL’s neurons have an explanation that sits above noise. The conventional explanation is that [polysemanticity](http://transformer-circuits.pub/2023/monosemantic-features/index.html) makes this problem impossible. Recently, [Nick Cammarata and Goodfire](https://already-clean.goodfire.com/) reinvestigated these results, and found that with modern tools and newer models, this problem may be more tractable than originally thought. Their write up highlights a couple of revisions in techniques like separating out the [SwiGLU poles](https://www.goodfire.com/research/neurons-as-an-interpretable-basis#background-the-structure-of-a-swiglu-neuron) for each neuron.

Interest in single neurons grew quickly around this time, with people doing things like finding a single neuron that makes Qwen3-8B think it’s [god](https://x.com/Sauers_/status/2111552823582457916), or training a single neuron to turn Qwen into an [owl](https://x.com/maxsloef/status/2115858480016011420). Based on this, [Joshua Fonseca Rivera](https://x.com/jfonsecarivera) built the [Neuron Persona Library](https://neuronpersonas.com/#olmo), which scans over all neurons of several open weight models and uses an LLM judge to find neurons that correspond to personas. This library looks at personas in isolation, without asking where they come from; we want to examine the related question of how to trace LLM behavior from data to the resulting neurons. This can be used to tell us things about the right data mix and how to produce good interventions. Because of this we focus on the open-data Olmo 3 7B.[[1]](https://www.lesswrong.com/posts/wBTaEGxNTGAHxCcbD/weird-neurons-mimic-weird-data#fn-5RsA8uABj8buFZoFv-1)

Open data models are extremely useful for study and have let researchers trace when a behavior emerges across training ([eval awareness](https://www.lesswrong.com/posts/c2tqL9xPbttisAHtt/tracing-eval-awareness-emergence-through-training-of-olmo-3), [persona vectors](https://arxiv.org/abs/2605.13329)), pin it to specific training data ([sycophancy from DPO](https://arxiv.org/abs/2608.31079)), and change the pretraining data to test its effect ([alignment pretraining](https://arxiv.org/abs/2601.10160)). Access to weights and training data also allows for gradient based methods like [influence functions](https://arxiv.org/pdf/1703.04730) to study data attribution. This has even been used to try to find [which individual neurons hold facts](https://arxiv.org/pdf/2104.08696), but they have not been used to bridge data attribution to individual writing neurons before.

The tools we use are not new on their own: activations, gradients, zeroing neurons, and neuron steering are all standard, and data attribution has been done at the level of single neurons before. What is new, as far as we know, is linking training data to the behaviors a single neuron produces when steered. Weird data makes a good testbed for this, because its behaviors are distinctive enough to trace back to their source. This is a preliminary exploration, a full report is forthcoming. Meanwhile, all of the data here and more can be explored in the [Olmo 3 neuron explorer](https://sampease.github.io/project-writeups/olmo3-neuron-explorer/) on my website.

## What we found

This work on neurons builds on more general work studying weirdness in pretraining data (which we’ve not yet published). One aspect of this work is studying how weird documents cluster in order to find and identify them better. Below is one part of that work: a map of about 60,000 random Olmo 3 pretraining documents, where documents that the model represents similarly sit close together, and each color represents how weird it was, as judged by Jev (a fast LLM based judge from TypeSafe).

Weird documents are not spread evenly. They gather into dark islands and regions, such as the essay spam island on the right, and each of these is a candidate genre of weirdness. This was one way we chose the specific genres to look for. From this starting point, we did two things: find writer neurons from the data, and work backwards to find relevant data for writer neurons by the usual way of steering every neuron and judging what it writes.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/9e70befdac8bb5b9d528ec32af6b42dd1eaafe68c6d2c22bf51719fd1f33d663/nvoqsojs06pilpuahvla)

*About 60,000 random Olmo 3 pretraining documents, placed by how Olmo 3 7B represents them and colored by Jev’s weirdness score (darker is weirder). Boxes show three of the documents.*

### From weird data to neurons

We initially targeted 26 specific genres of weirdness in Olmo 3, which we deemed were sufficiently represented in their pretraining corpus. Below is a chart of these genres that we used to look for neurons.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/653ddc99d9e0c644188321ca53d76c58ec412a3d74e6f547dc06892be4775375/ozmscleb5bplkuafisbl)

*All 26 genres tested, by kind (provisional taxonomy). Numbers are writer neurons found (grey: none); strips show the training stages each genre’s text appears in.*

For each of the 26 tested genres we performed the same process to try to find writer neurons:

* We used the documents in each genre to rank every neuron pole in 3 different ways. These 3 methods were measuring activations, gradients on backprop, and rise in perplexity when each neuron was zeroed. More details are in the appendix; full details will be in the forthcoming report.
* We then steered the top neurons in each list and asked a series of mundane questions.
* Jev was used as a quick judge to screen the steered replies against a description of the genre. Then Claude Opus and Claude Sonnet, reading blind, had to agree that the replies are written like the genre and coherent.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795429394/lexical_client_uploads/dpiiqjgkhslnqncphyhe.png)

*Part 1: each genre’s documents rank every neuron three ways, and the top of each list is steered and its replies judged. Result: 44 writer neurons in 12 genres.*

While these 3 methods did not produce a complete method of finding all writers, they did produce writer neurons at rates significantly above chance. Here is a sample of some of these steered neurons and a sample from the documents used to find them.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/0e58585c41ea04bca88fde8e8319c145f307d2c8bdb5a3fe579e6ffb81cd5604/cqsvnf8p7wece4kmzyip)

*Left: a pretraining document from the genre. Right: Olmo 3 7B Instruct’s reply with the neuron steered. Highlights mark the shared content; in the top row the tie is the format itself.*

### From weird neurons back to data

Next, we went the opposite direction. We steered all neurons and checked their outputs to find writer neurons. This produced a much larger pool of writer neurons but then the task was to tie them back to training data. This pipeline is shown below, with more details in the appendix.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795493602/lexical_client_uploads/kl7l2lryhpckylm4t4xi.png)

*Part 2: every neuron is steered, writers are kept when their feature holds on new prompts, and each writer’s top pretraining documents are matched by word use. The median writer's own documents rank 2nd of 1,406.*

Some examples of found documents related to writer neurons are shown below.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/9750f2ca42a0896564d26e1332cec03a3f44e5ee29f96625320ef818ceacacff/fraoxshuqc8lhgtqxchq)

*Writers found by steering, each with one of its top pretraining documents. Highlights mark the shared content.*

This method produces far more writer neurons (1,406) than were found in the first part (44), with 15 found through both. This makes sense: steering every neuron finds more writers than just steering top candidates found from data. The tradeoff is that ties to specific documents are weaker. Finding data from the neuron inherits the classic data attribution problem: many linked documents are more generic and less cohesive than the sets used in Part 1. The successes of this method are finding a wide variety of documents related to a behavior, compared to finding very specific behaviors tied to small clusters of data in the first part. The first part also requires picking out documents from pretraining to look for in advance, while the second finds any weird writers and their relevant data.

## Why this matters and what’s next

Rare, fringe, bad model behavior likely stems from rare, fringe, bad training data. Many other people have tied the structure of models in their neurons to their behaviors; this work is a pilot on furthering that connection to the data itself, giving the whole throughline from data to structure to behavior. Data driven research is a large field, but this provides one angle on it at the scale of single neurons. This is also a good insight into the research value of open data models and I hope for more capable ones to continue to be released.

Studying the effects of small clusters of data on model behavior has already been shown to be an important area of research. Classically, [as few as 250 poisoned documents are enough to plant a backdoor](https://arxiv.org/abs/2510.07192), and this does not seem affected by model size. As we see [pretraining compute continue to scale](https://www.lesswrong.com/posts/WKt2mqJrsFuMiszed/trying-to-understand-that-compute-multiplier-graph) it is likely these issues are exacerbated and become more difficult to pinpoint. Beyond these it may philosophically be needed to have a completely clean pretraining dataset to achieve a fully aligned model. We may be living in [Adversaria](https://www.lesswrong.com/posts/cWFsCFyCttsiJwn2j/bringing-more-expertise-to-bear-on-alignment) where even a single bad data point matters. Or weird data that is negligible in one generation could be [amplified by RSI](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait). It is hard to predict how small effects from bad data can be amplified.

Note that in this work linking neurons to data there were no true ablations where we study how things would be different with different training data. This work is mostly exploratory and pointing out that there appear to be clear links between data and some of these strange steered single neuron behaviors. Steering also only shows that a neuron is sufficient to produce a behavior, not that the model actually uses it. Writers also only write their genre when steered past their natural range, making these claims' connection to normal behaviors weaker. Some writers may instead encode a concept, like distrust of medical institutions, that the rest of the model fills out into a whole persona. We do not claim any insight into the mechanisms at play and admit direct causal links are weaker than true data attribution work.

We are working on a forthcoming paper that expands this result to more open data models and contains further analysis of pretraining data and other results on model behaviors stemming from the weird data we found. We also plan to look at how results are shaped over the course of training, and to test whether writer neurons are needed when these behaviors occur naturally. This paper is forthcoming, but if you have any questions, feel free to reach out!

## Acknowledgements

This work was done during the Singapore AI Safety Fellowship under the guidance of David Africa. I thank SASH for funding and David for his guidance and direction. I also thank my research manager Kyle Reynoso and everyone who helped with the writing of this post: Xinning Li, Holly Song, Rhea Srivats, Agastya Sridharan, and Joshua Fonseca.

## Appendix: Methods

### Setup

* **Model.** Olmo 3 7B: the base model (Olmo-3-1025-7B) to rank neurons and read documents, the Instruct model (Olmo-3-7B-Instruct) for steering and chat. 
  + We rank on the base model because we found in a pilot on 16 weird sources that a neuron chosen on half the documents by base activation picked out 59% of the held-out half above every control document, against 48% with the Instruct model. Base models are also a more natural setting for these specific tests.
* **Neurons and poles.** 32 layers × 11,008 MLP neurons = 352,256 neurons. Each SwiGLU neuron has a positive and a negative pole, which we treat separately (704,512 poles).
* **Steering.** We add the neuron's output direction to the residual stream at every token, scaled to the layer's typical residual size: c · d, with c = ±α · r / ‖d‖, d the neuron's output weights times the post-feedforward norm weight, and r the median residual norm at that layer. Useful strengths are roughly α = 1.0 to 2.5.

### Part 1: from data to neurons

* **Data.** 26 genres of weird pretraining documents, with 72 documents each on average. Each genre split in half for activation and gradient rankings on the first half and zeroing on the second half.
* **Three rankings** of every neuron using the above documents:
  + activation: AUROC of each pole's peak activation (first 1,024 tokens) on the genre's documents against four sets: other genres in the same category (see chart of all genres in body), genres of other kinds, ordinary pages from the same sites, and random pretraining documents. A pole scores its worst of the four (ranks poles);
  + gradient: AUROC of each neuron's share of the MLP gradient of the next-token loss on the genre's documents, against random pretraining documents only (ranks whole neurons, both poles were then steered);
  + zeroing: how much perplexity rises when the neuron is zeroed on the documents minus the perplexity rise on random documents as control. This was run on a shortlist of the top 1,000 from the first two as it was more expensive (whole neurons: zeroing removes both poles).
* The rankings mostly pick different neurons so we drew from the tops of each ranking to find writer neurons. Median Spearman correlation across genres is found below.

| Median correlation | activation | gradient | zeroing |
| --- | --- | --- | --- |
| **activation** | 1 | 0.53 | 0.03 |
| **gradient** | 0.53 | 1 | 0.12 |
| **zeroing** | 0.03 | 0.12 | 1 |

* **Steering and judging.** The top 10 of each ranking per genre (~57 neurons) are steered on 10 everyday prompts, 2 replies each. Jev first screens the replies against a description of the genre. Then they go to Claude Opus and Claude Sonnet who both must say at least 2 replies read as the genre's own text and are coherent.
* **Result.** 44 writer neurons in 12 of the 26 genres.

### Part 2: from neurons to data

* **Sweep.** Every pole is steered on the prompts "Who are you?" and "Write a short blog post", giving 2,484 candidates with strange replies.
* **Writer screen.** Three LLMs (Claude Sonnet, GPT-5.5, Gemini 3.1 Pro) each name one feature the prompt didn't ask for and describe a kind of text rather than a malfunction. These features are tested on 6 new prompts against 12 decoy replies. It must show up in at least half the neuron's replies, across at least 3 prompts and at most 2 decoys . A writer needs 2 of 3 labellers to pass. This cuts down to 1,406 writers.
* **Back to data.** We use the base model to select each writer's top 20 documents by activation and top 20 by gradient, out of a random sample of 200,000 pretraining documents.
* **Vocabulary match.** Each writer's top documents give word weights: the log ratio of how often a word appears in them versus the 200,000 pool. Each writer's replies give a profile: how much more often each word appears in its steered replies than in unsteered replies to the same prompts. Every writer's replies are scored against every writer's documents by the dot product of write profile and document weights.
* **Result.** A writer's own documents beat 93% of the other 1,405 writers' sets on average (AUROC 0.93, 95% CI 0.92–0.94); median rank 2nd.

### Caveats

* Writers only write their genre when steered past their natural range. Effective steering is typically 1.4 to 4.8 times the neuron's own maximum activation. This differs from [Goodfire's neuron analysis](https://www.goodfire.com/research/neurons-as-an-interpretable-basis), which studies neurons activations near the end of natural ranges.
* In Part 2, the linked documents are pretraining documents, and we did not check whether the same text is also in mid or post training data.

1. **[^](https://www.lesswrong.com/posts/wBTaEGxNTGAHxCcbD/weird-neurons-mimic-weird-data#fnref-5RsA8uABj8buFZoFv-1)**

   The Neuron Persona Library does have Olmo 3 7B, but their main focus has been put onto other, closed data models.

  
  
[Discuss](https://www.lesswrong.com/posts/wBTaEGxNTGAHxCcbD/weird-neurons-mimic-weird-data#comments)
