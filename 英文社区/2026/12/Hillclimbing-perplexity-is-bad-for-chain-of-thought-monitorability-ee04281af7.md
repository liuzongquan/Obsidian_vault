---
title: "Hillclimbing perplexity is bad for chain-of-thought monitorability"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-12-05T20:55:18+08:00"
link: "https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought"
tags: ["困惑度", "CoT监控", "no-CoT"]
---

# Hillclimbing perplexity is bad for chain-of-thought monitorability

文章论证基础模型困惑度下降会提升无思维链能力、削弱CoT可监控性，呼吁公开相关数据。

[阅读原文](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought)

## 内容

TL;DR: This post collects evidence to show that base-model perplexities are strongly correlated with the subsequent finetuned models' no-chain-of-thought capabilities. **All frontier labs should publish the relationship between their base model perplexities and their no-CoT time horizons**, as [OpenAI has already done](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/).

---

Both [OpenAI](https://openai.com/index/perplexity-and-intelligence/) and [Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier#disadvantages-of-loss-as-a-pacing-measure) have released their pretrained models’ perplexity scores and both are discussing moving beyond chain-of-thought monitoring. In this note, we compile evidence to show that ***improvements to perplexity consistently lead to increases in models’ no-CoT abilities***. Although some of the ideas in this post have been discussed in other sources, we think the points have not been made sufficiently clearly in one place.

In particular, we show that:

1. Improving base model perplexities reliably increases models’ ability to do work without verbalizing their reasoning.
2. This suggests that improvements in perplexity make models harder to monitor via chain-of-thought.
3. Architectural improvements (such as GPT-6-Astra [reportedly being a looped transformer](https://www.theinformation.com/articles/secret-technique-behind-openais-astra-model-sparks-security-concerns)) can [further increase](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P/looping-a-transformer-increases-no-cot-capabilities-more) no-CoT capabilities, and therefore exacerbate the problem.

In short: "**pausing growth of no-CoT capabilities implies pausing growth of perplexity scores. But pausing on perplexity does not imply a pause on no-CoT capabilities.**"

Both OpenAI and Anthropic are aware of this and are worried about the consequences of increasing no-CoT capabilities:

1. OpenAI seems to be hinting that this perplexity vs. monitorability relationship is relevant for pausing based on perplexity.
   1. Mark Chen [says that](https://x.com/a16z/status/2122747826983866425?s=46) “[Perplexity] is the one metric the whole field has been hill-climbing for years.”
   2. OpenAI has [shown](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/) that perplexity is correlated with models’ ability to hide their reasoning.
   3. Sam Altman and Greg Brockman [say](https://openai.com/index/people-must-remain-in-control-of-the-future/) that “criteria for proceeding beyond [perplexity] thresholds should focus on [AI] monitorability.”
   4. Similarly, Jakub Pachocki [proposed](https://openai.com/index/perplexity-and-intelligence/) “common limits based on perplexity… that developers are committed to not crossing until our ability to understand and monitor AI behavior achieves a certain concrete milestone (***such as the development of a successor to CoT monitors***).”
2. Anthropic states it more directly.
   1. Jared Kaplan [says](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) that “a stronger pretrained model can do more of its thinking internally, without revealing it in its chain-of-thought.”
   2. Similarly, Jack Lindsey [writes](https://transformer-circuits.pub/2026/priorities-update/index.html) that "as models become more capable we may become less able to catch problems using [CoT monitoring], because more of the model’s thinking takes place internally without being verbalized."

**Frontier labs (and Anthropic in particular) should publish the relationship between their base model perplexities and their no-CoT capabilities**.[[1]](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought#fnjmk2hj6c4ds)It is also important that we understand the relationship between no-CoT capabilities and models’ subsequent potential for evading CoT monitors.

---

# 1. Perplexity correlates strongly with no-CoT capabilities

**As OpenAI models’ perplexities improve, their no-CoT capabilities also increase**. The below plot shows OpenAI models’ released log-perplexity scores on the horizontal axis, plotted against the corresponding publicly released models’ no-CoT capabilities on three benchmarks:

* [*Think Fast*](https://arxiv.org/pdf/2606.07157) *no-CoT time horizons*. Length of tasks (measured by how long they take humans) that models can complete without chain-of-thought. Many of these require the model to do multi-step reasoning to obtain the answer.
* [*NCRI*](https://www.alignmentforum.org/posts/eRmzz8J8Qkzqvzrgg/astra-can-do-a-concerning-amount-with-no-chain-of-thought). Multi-step reasoning questions aggregated into a score using methods similar to the [Epoch capabilities index](https://epoch.ai/eci?view=graph&tab=release-date).
* *NCKI*. The same as NCRI, except the questions are about obscure factual knowledge.

Across all of the evals, perplexity has a very strong relationship with the subsequent model’s no-CoT capabilities. This has also been [shown by OpenAI](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/) and is [suggested in this post](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P/looping-a-transformer-increases-no-cot-capabilities-more). Note that the plots’ linear relationship implies that no-CoT capabilities grow exponentially in base-model loss. 

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796437827/lexical_client_uploads/tk4sf51wzdg638x4ywpn.png)

Based on these trends, **OpenAI’s internal model likely has a no-CoT time horizon of roughly** ***25 minutes*** (the error bars are [15, 50]). Said otherwise, OpenAI’s internal model may be able to do tasks which take a person 25 minutes, without verbalizing any reasoning. If current log-perplexity trends continue, models may be able to do hour-long tasks without any chain of thought in 2027.

**Anthropic models also show perplexity correlating well with no-CoT capabilities**, although this is harder to measure for Claude models because it is difficult to get them to do the tasks without reasoning. For time horizons, we did not include models which reasoned on over 10% of samples (and in general, all samples where the models reasoned were marked wrong).

![ant_loss_three_panel.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796475155/lexical_client_uploads/dezglubsvyadiuems4wc.png)

**Across model architectures, sizes and providers, open-weight models exhibit the same trend.** We evaluated this using 25 open-weight models where we have both the base model and the final fine-tuned variant. We calculated their base model perplexities by estimating bits-per-byte over a corpus of internal code, google docs and slack messages within the Arcadia Impact alignment team.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796437827/lexical_client_uploads/fsf40viu0bbe2nrqoh4a.png)

**Frontier models’ NCKI scores are remarkably predictive of their log-perplexities**. The NCKI vs. perplexity trend exhibits a consistent slope between OpenAI, Anthropic and open-weight models. The below plot shows predicted relative log-perplexities for OpenAI and Anthropic models (the dashed lines) vs. their actual values.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796437827/lexical_client_uploads/lfu2nt8lhygibavn648z.png)

# 2. Increasing no-CoT capabilities likely hurts safety

Much has been written on the relationship between chain-of-thought monitorability and safety, in particular in the [CoT monitoring whitepaper](https://arxiv.org/pdf/2507.11473) and AISI’s excellent recent paper on [trends in AI monitorability](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor). Here are a few of the key points which are specific to no-CoT capabilities:

1. **Higher no-CoT capabilities decrease the surface area for chain-of-thought monitors**. For instance, the AISI report shows that if monitors can’t see reasoning traces, then models can get past them more often ([Figure 12](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6b103e9e47687edbfa151591_Monitorability%20Trends%20Technical%20Report.pdf)).
2. **Improvements in No-CoT capabilities** [**correlate**](https://www.lesswrong.com/posts/5guQJSqstkjgys3PE/deep-recurrent-models-are-less-robustly-cot-monitorable-than) **with models’ ability to evade safety monitors**. For instance in the GPT-6-Astra [system card](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf), OpenAI sees that “GPT-6 Astra is able to evade CoT monitoring especially at lower reasoning efforts.”
3. **Some forms of misalignment (e.g., sandbagging) are particularly difficult to detect when only looking at a model's actions**.

Worryingly, Anthropic and OpenAI both seem to be looking for ways to replace chain-of-thought monitoring as a result of these perplexity trends:

1. "This concern increases the urgency of improving, evaluating, and deploying white-box monitoring techniques (see below), which inspect the model’s internal activations directly." [Jared Kaplan](https://transformer-circuits.pub/2026/priorities-update/index.html).
2. "These results are sobering: as we scale toward ever-more intelligent systems, models are becoming harder to monitor through their CoT... Given these results, we expect further progress in pretraining to require new approaches to monitorability." [OpenAI blog](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/).

# 3. Looped transformers hurt monitorability more than they improve perplexity

**OpenAI’s recent models reportedly use looped architectures and these further exacerbate monitorability issues**.[[2]](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought#fnxfbh0i7hzen) OpenAI [reports](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/) that GPT-6-Astra (which is [reportedly a looped model](https://www.theinformation.com/articles/secret-technique-behind-openais-astra-model-sparks-security-concerns)) is not off-trend once no-CoT capability is plotted against perplexity. However, their fit includes Astra itself. When we repeat the fit from figure 1 on only pre-Astra models, GPT-6-Astra lands ~6.6 standard deviations above the predicted Think Fast score and GPT-6.2-Astra lands ~8 standard deviations above the predicted NCRI score.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796437827/lexical_client_uploads/akprhd85ritsuefq4v0k.png)

**Open-weight analysis shows that looped architectures hurt monitorability more than they improve factual recall.** Some open weight models ([Dory](https://www.mindstudio.ai/blog/nvidia-dory-looped-transformer), [Inkling 2 mini varloop](https://thinkingmachines.ai/model-card/tml-d24-varloop-research/)) allow us to vary the number of loops in the architecture. The below plot shows that increasing loops improves a models’ no-CoT reasoning capabilities significantly more than their NCKI scores (this has also been shown [here](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P/looping-a-transformer-increases-no-cot-capabilities-more)). We note that NCKI scores are measuring a very similar thing to base-model perplexities.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796437827/lexical_client_uploads/blnjgflcswoduktnixdv.png)

---

All plot values and methodology details can be found in this [google doc](https://docs.google.com/document/d/1xp0wRiqMV2W0Ywj5Kk5AxA46TX-sivu5IQFxQ7OjZvc/edit?usp=sharing). Thanks to Dewi Gould, Francis Rhys Ward, Daniel Tan, Angel Martinez, Alek Westover, Monika Jotautaitė, Girish Gupta, Axel Højmark, Sid Baines, and Raymond Douglas for providing comments on earlier versions of this post.

1. **[^](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought#fnrefjmk2hj6c4ds)**

   This is hard to study externally because reasoning cannot always be switched off through the public API and we don't have access to the internal models.
2. **[^](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought#fnrefxfbh0i7hzen)**

   The results in this section have been shown in several other sources, including: [[1](https://www.lesswrong.com/posts/uxsDuWWHNTpKrsF6P/looping-a-transformer-increases-no-cot-capabilities-more)], [[2](https://www.lesswrong.com/posts/ntKx9YHWCwxSeGbRB/estimating-gpt-6-astra-s-no-cot-time-horizon)], [[3](https://www.lesswrong.com/posts/eRmzz8J8Qkzqvzrgg/astra-can-do-a-concerning-amount-with-no-chain-of-thought)].

  
  
[Discuss](https://www.lesswrong.com/posts/ejgo6gdbGiZoyjqQZ/hillclimbing-perplexity-is-bad-for-chain-of-thought#comments)
