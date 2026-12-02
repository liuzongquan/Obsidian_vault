---
title: "Thinking Machines' looped model gains no-CoT reasoning unevenly across tasks"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-12-02T14:46:52+08:00"
link: "https://www.lesswrong.com/posts/kgny2dKg9gCj6GNCR/thinking-machines-looped-model-gains-no-cot-reasoning"
tags: ["循环模型", "NoCoT推理", "TML-d24"]
---

# Thinking Machines' looped model gains no-CoT reasoning unevenly across tasks

在Thinking Machines循环模型上测1-5次循环，发现推理任务受益、召回任务停滞，并开源代码。

[阅读原文](https://www.lesswrong.com/posts/kgny2dKg9gCj6GNCR/thinking-machines-looped-model-gains-no-cot-reasoning)

## 内容

## **TL;DR**

* **Goal:** Discovering loop-assocaited behaviour on different tasks.
* **Key Finding:** More loops improve performance on reasoning-required tasks but stagnate on recall-associated tasks.
* **Setup:** We ran our experiments on the Thinking Machines TML-d24-varloop-research model for 1-5 loops on the NoCoT benchmark dataset. We release the code here: [Github](https://github.com/MaheepChaudhary/nocot-bench).

**Why it matters:** Loop models may pose a safety risk because their looping ability enables implicit reasoning. Therefore, it is important to study how loops behave across different task types.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796193926/lexical_client_uploads/ypssyz2qwdpzzhqxdzhz.png)

***Figure 1.*** *Each point is one task. Performance gain beyond the model's overall improvement from 1 to 3 loops in TML (y-axis) and 1 to 8 in Dory (x-axis).*

## **Background**

*This post was inspired by* [*Neel’s comment on Westover and Kuhn's Dory article*](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P) *about task differences. This post repeats the experiment on a second looped model to see if the pattern holds beyond Dory.*

* **Utilitarian:** We envision loop models as the next step toward making AI more decentralised and local, since they can compute similar things to their adjacent larger models, just with more time. At present there exist only a few **publicly released** loop models, including [Ouro](https://arxiv.org/abs/2510.25741), [Huginn](https://arxiv.org/abs/2502.05171), [NVIDIA's Dory](https://arxiv.org/html/2611.03998v1), and [Thinking Machines' Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/).
* **Safety:**
  + *Why CoT matters:*Some see CoT as a scratchpad on which models write their internal thoughts (1). Others see it as text where models can write whatever they want—often disregarding it as unfaithful (2). Both are partly right. A third view is that CoT is an intermediate state, similar to activations, that the model uses to reach its output, with one difference: we can read it. That makes it a crucial signature of model state (3). Looped models move part of that state out of the CoT and into loops we cannot read. Reasoning without CoT is also growing: no-CoT task horizons have roughly doubled each year [[Redwood](https://www.lesswrong.com/posts/6m29SfjbittooYojj/latent-reasoning-architectures-would-likely-undermine-cot); [Think Fast](https://arxiv.org/pdf/2606.07157)].
  + *Unknown Emergent Capabilities at scale:* Loop models remain an open challenge in the AI Safety Space, due to limited knowledge of emergent capabilities at scale and monitoring issues that come with the architecture.
  + *Limited CoT Traces:* Limited CoT traces: Looping raises no-CoT reasoning more than general capability ([4](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P)), and in a toy setting, a model with a recurrent latent connection learned to hide its reasoning from a monitor much faster than a matched standard model ([5](https://www.lesswrong.com/posts/5guQJSqstkjgys3PE/deep-recurrent-models-are-less-robustly-cot-monitorable-than)). Interpretability tools can partly read latent reasoning in a small continuous-thought model ([6](https://www.lesswrong.com/posts/YGAimivLxycZcqRFR/can-we-interpret-latent-reasoning-using-current-mechanistic)), but whether this works for looped models largely remains under-explored.

## **Setup**

## 

We did the experiments on the Thinking Machine TML-d24-varloop-research model for 1-5 loops on the NoCoT benchmark dataset. The remaining details are in Table 2.

## **Result 1: Looping helps some tasks more than others.**

***Figure 2.*** *Each panel is one task. The figure shows numbers for the Dory model at loops 1, 2, 4 and 8 (dark dots), and the Thinking Machines TML-d24-varloop-research model at 1 to 5 loops (blue dots, larger and darker with more loops). Grey dots are other released models, and the line is their running median. Across: a model's overall no-CoT score. Up: its accuracy on that task. A looped model that climbs above the grey cloud is gaining more on that task than its overall improvement predicts. We see a clear similarity between the two looped models: both climb furthest above the cloud on recheck\_v2 and recon. Dory values are read from a published chart and are approximated from* [*Neel’s chart*](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P)*.*

When we go from 1 loop to 3 loops, the model's reasoning score without CoT goes up by 9.0 points. But this gain is not the same for every task. In Figure 3, two tasks, recheck\_v2 and recon, go much higher than the other models, while most of the other tasks stay close to them. If we remove these two tasks, the gain is only 4.5 points. So we cannot say for sure that the model improves on all reasoning tasks. Dory also shows the biggest gain on the same two tasks. *This suggests that the pattern comes from looping itself, and not from how one model was trained.*

## **Result 2: Reasoning Rises; Knowledge Doesn’t**

## 

***Figure 3.*** *(3a) Showcases jump over different loops for the 2 tasks with the highest jump: recheck (spot the wrong sum) and recon (spot the mismatched number). Both of them gets the highest jump in the 3rd loop, and either stagnates or rises minimally. Whereas in (3b) we observe negligible jump over different loops. Showcasing a clear advantage of loops for the reasoning-assocaited tasks.*

**During the 5 loops, we observe a large jump nearly in the 3rd loop.** Post 3 loops the performance of recheck\_v2 stays within ±1 point, whereas it increases slightly for recon, as shown in Figure 3. recheck\_v2 (finding and fixing the wrong line in a computation sheet) increases from 2% to 19%. Recon (spotting the mismatched number) increases from 5% to 16%, and another 3 points post-3 loops, as shown in Figure 3.

On the other hand the **factual tasks "code\_fact", "archive\_fact", "wiki\_fact" show little or no improvement**: code\_fact rises from 27% to 31%, and the other two stay flat. In all three the model must answer from memory, with no document given. code\_fact asks which library module defines a given function, archive\_fact asks for the first author's surname given only a paper's title, and wiki\_fact asks for a person's year of birth. 

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796193922/lexical_client_uploads/griazdusiud2blplzils.png)

***Figure 4.*** *The diagram show the samples of different tasks including recheck\_v2, recon, code\_fact, archive\_fact, and wiki\_fact, with their inputs and with their outputs. On top of the column, the name of the task and what it does is stated.*

## **Limitations:**

We recognise the following reasoning of our experiment:

* **One model only.** We only tested the TML-d24-varloop-research model. Other looped models like [Ouro](https://arxiv.org/abs/2510.25741) and [Huginn](https://arxiv.org/abs/2502.05171) are still left for experimentation.
* **Dory values are approximate.** The numbers for Dory in Figure 2 are approximate: we read them from a published chart and did not compute them ourselves.
* **Some tasks could not be judged.** We were not able to reliably evaluate step-by-step tasks such as arithmetic and symbolic, as the model writes reasoning before answering on most rows, so their scores may be lower than its real ability.
* **Our scoring is unofficial.** The model often gives an answer and then starts reasoning. The benchmark counts such rows as invalid, so no setting gets an official rank. We scored the answer given before the reasoning.
* **The model was trained mainly at 3 loops.** The jump from 2 to 3 loops may partly come from that training, and not only from the extra loop.
* **A general gain is not proven.** Outside recheck\_v2 and recon, the gain is small and its interval almost reaches zero.

## **Next Steps:**

As next steps, we are exploring whether CoT computation itself can act as a metric to detect deception by the models, since it requires substantial reasoning compared to simply giving the right answer.

## **Acknowledgement:**

We are deeply thankful to Nick Kuhn, Alek Westover, and Neel Nanda, whose work helped shape this article. 

  
  
[Discuss](https://www.lesswrong.com/posts/kgny2dKg9gCj6GNCR/thinking-machines-looped-model-gains-no-cot-reasoning#comments)
