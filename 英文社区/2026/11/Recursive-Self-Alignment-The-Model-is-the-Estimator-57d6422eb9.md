---
title: "Recursive Self Alignment: The Model is the Estimator"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-26T19:54:34+08:00"
link: "https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator"
tags: ["递归自我改进", "对齐研究", "RSI"]
---

# Recursive Self Alignment: The Model is the Estimator

LessWrong 文章提出在递归自我改进阶段模型本身成为估计器，需重新设计对齐范式。

[阅读原文](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator)

## 内容

*Alignment research has historically been undertaken from the position that we should solve it before the intelligence explosion. But the intelligence explosion has already begun. We investigate what an alignment paradigm might look like in the time of RSI. This is intended to be the first post in a sequence I’m writing.*

## The model is the estimator

In classical learning theory, learning decomposes into approximation (e.g. can our model represent the goal?), estimation (how well can we infer it from finite, noisy data?), and optimization (e.g. gradient descent).

[METR’s October 2026 report](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#executive-summary) argues that the source of recent acceleration is not training scale-up, and attributes most of it to AI assistance. [Dwarkesh Patel and Jerry Han argue](https://www.dwarkesh.com/p/pretraining-progress-is-mostly-data) that pretraining progress has mostly come from data quality, while noting that recent gains have come largely from RL. One can imagine the RL analogue being more interesting here: RSIing on data quality might look like having models remove or fix broken or hacky environments.

So we should expect that during RSI, models are not only making all the small decisions about the training process that might impact the incremental alignment of the final model (e.g. forward KL covering support vs reverse KL seeking modes), but also determining their own reward functions (inferring what the researcher actually meant, given the existing, broken signal, and perhaps some messy feedback, in order to rewrite the training signal for the next run). Thus, in a learning theoretic sense, the model itself becomes the estimator in the meta-optimization process that is RSI, with the researcher’s intended reward as the estimand.

In this paradigm, the model eventually must become responsible not only for estimating reward, but also for applying alignment techniques like CoT monitoring and interpretability.[[1]](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fnimnuxsis5hg)

## Incremental alignment wins are often capabilities wins

Prosaic alignment wins found this way lead to capabilities improvements. How? Better environments improve not only specification and estimation (what the RL signal is pointing at) but also optimization (in this case, less noisy and less biased signal). And because the RL signal is better pointed at the objective (solve this coding challenge) rather than a proxy (solve this coding challenge OR reward hack), our process better optimizes for the objective, leading to a model that is both more aligned and more capable, especially per unit time, money, and optimization pressure.[[2]](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fndftcly4vgf9)

Bias in favor of alignment then amounts to favoring generalization over convergence — getting better at hitting the right target over getting better at pumping more optimization pressure into it.

This is potentially heartening: because incremental improvements to alignment lead to incremental improvements to capabilities, labs have an incentive to build better alignment-estimators and to use them in their RSI loops, which reduces the amount of optimization pressure needed to accomplish any given "prosaic capability". [[3]](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fn8ny1q1tqr7m)

Now, stopping a coding model from deleting unit tests is obviously a long way from friendly AI. But as RSI moves into messier, open-ended research tasks, fixing broken rewards starts requiring the model to generalize to actual human intent, and I argue prosaic alignment and deep alignment may sit on the same curve, even if commercial incentives don’t follow that curve by default.

By default, however, we should expect that the capability process will likely converge faster than the alignment process (if the latter converges at all), and we have no guarantees about smoothness. [[4]](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fnpkkjlw5yzv8) It may be important to study ways in which we might be able to empower differential alignment gains over incremental capability gains in this context.

Moreover, this “incremental” frame is worth examining. It falls out, somewhat necessarily. of the learning theory framing, but it draws a throughline between prosaic alignment and friendly AI that old-school friendliness researchers will rightly object to. In the next post, I'll discuss why, in the context of modern LLM training, I think there may be a better chance this path exists than we may previously have thought. I’ll lay out a frame of alignment as generalization, capabilities as convergence, and white-box methods like interp (and methods like CoT monitoring) as regularization.

1. **[^](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fnrefimnuxsis5hg)**

   To be clear, I'm not necessarily saying that the model is a *good* estimator by default, just that it is used as one in an RSI loop.
2. **[^](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fnrefdftcly4vgf9)**

   More generally, not reward hacking makes the model more useful, because it’s more prosaically aligned to what you want to do, and because cleaner training signals are easier to optimize.
3. **[^](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fnref8ny1q1tqr7m)**

   On the other hand, focusing on fewer, less hacky environments doesn't automatically mean less optimization pressure. RL scaling may well be currently bottlenecked on RL environment quality, so fixing them may let labs push optimization even harder.
4. **[^](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#fnrefpkkjlw5yzv8)**

   That is, we don’t know how the shape of (automated) graduate student descent compares to GRPO, and we don’t have a clear picture of how to apply optimization pressure to teach the model to *act* on its knowledge of the experimenter.

  
  
[Discuss](https://www.lesswrong.com/posts/qvy8Tvhzg2PgfvHcs/recursive-self-alignment-the-model-is-the-estimator#comments)
