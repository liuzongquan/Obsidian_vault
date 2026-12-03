---
title: "How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 80
published: "2026-12-04T01:00:03+08:00"
link: "https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a"
tags: ["Olmo-3.1-32B", "评估意识", "Post-Training Diffing"]
---

# How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3

研究用 Post-Training Diffing 定位 Olmo-3.1-32B 言语化评估意识的训练数据来源，并给出 RL 选择机制框架。

[阅读原文](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a)

## 内容

*TL;DR:*

* *We perform Post-Training Diffing experiments to isolate a particular dataset within the Dolci training stack—precise instruction following—as likely partially causally responsible for Olmo-3.1-32B's high rates of verbalised evaluation awareness (VEA). Concretely, we demonstrate that upsampling this environment increases VEA rates over the course of RL, while downsampling decreases them.*
* *We develop a general formal framework for reasoning about how RL selects for cognitive traits. Applying it to VEA in our post-training runs, we identify an important, but unintuitive, mechanism of selection: rollouts which verbalise more are more likely to finish their CoT within their generation budget. We also investigate the causal impact of verbalisation on downstream behaviour.*
* *We validate this understanding on two held-out runs, showing that decreasing the generation budget further strengthens VEA selection, and increasing the budget weakens it.*

*This post contains a summary of the main experiments and results from our paper. For full details, we encourage you to read the full paper* [*here*](https://arxiv.org/pdf/2612.02221)*. You can find the checkpoints from our RL runs* [*here*](https://huggingface.co/geodesic-research/vea-selection-adapters)*, and the data from our experiments* [*here*](https://huggingface.co/datasets/geodesic-research/vea-selection-rollouts)*. We encourage others to perform further experiments with our models.*

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/dea08062c62e1f373ff57362457ccc1b2e0f736c6d07ef7061bc854c96f2b491/jhmkdovoyeksthxxs8ov)

Figure 1: **Overview of the paper.** Left: **Post-Training Diffing over the precise-IF share of the post-training mix leads to different VEA density**. We vary the proportion of prompts during RL taken from the Olmo precise instruction-following dataset (with the remainder selected uniformly from the remaining Olmo post-training datasets). We plot VEA density across seven evaluations, each normalised to its pre-RL density and averaged. Middle: **our quantitative metric for selection pressure allows us to identify distinct mechanistic pathways for increased density.** Shown here is our selection metric, Eq. (1), and its decomposition, Eq. (3). Right: **our mechanistic decomposition allows us to predict that changing the generation budget changes VEA**. This is subsequently borne out in two fresh runs (Figure 7); plotted here is average normalised VEA density, as in the left panel.

# Introduction

Reinforcement Learning (RL) comprises a significant fraction of the total compute used to train large language models. RL places direct selection pressure on the outputs of language models which are seen by the reward function. This typically excludes the internals and Chain of Thought (CoT) of the model—what we refer to as [model cognition](https://www.lesswrong.com/posts/oCcGiDzWYQeJkhhZY/developmental-cognitive-interpretability-a-research-agenda-1). Thus, [selection on model cognition](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1) is only indirect, via its association with behaviours seen by the reward function. Understanding how this indirect selection operates is an important part of ensuring that we can build models which have [the cognition we want](https://joecarlsmith.com/2025/08/18/giving-ais-safe-motivations/), *i.e.*, are doing the right thing, for the right reasons. For example, seemingly aligned behaviour of models in our evaluations may have [many different underlying explanations](https://www.lesswrong.com/posts/DTDoyDTtC8R3bCiTx/from-personas-to-intentions-towards-a-science-of-motivations): the model might be genuinely aligned, or may instead be [pretending to be aligned](https://arxiv.org/abs/2311.08379) while knowing that it is being evaluated.

In this post, we take steps towards giving a formal account of how RL selects for (undesired) cognition in language models. We propose a general framework, and apply it to a single worked example to illustrate how it can be applied. In particular, we use our method to understand the emergence of verbalised evaluation awareness (VEA) within the CoT during an RL post-training run on [the pre-RL checkpoint of Olmo 3](https://huggingface.co/allenai/Olmo-3-32B-Think-DPO). Language models are often able to [distinguish between evaluation or training contexts and deployment contexts](https://arxiv.org/abs/2505.23836); we use VEA to refer to [unprompted speculation](https://arxiv.org/abs/2505.14617) (within a training or evaluation context) about the possibility of being evaluated (and the purpose of the evaluation) within the CoT.

Evaluation awareness (whether verbalised or unverbalised) presents a challenge for measuring model safety; when models know that they are being evaluated for safety or alignment they may be [more likely to refuse harmful requests or give aligned responses](https://www.lesswrong.com/posts/5KHLQkW8M87FzbM5a/why-study-proto-training-gaming-as-an-adversarial-alignment). For example, [Aranguri and Bloom (2026)](https://www.goodfire.com/research/verbalized-eval-awareness-inflates-measured-safety) show that verbalised evaluation awareness inflates the measured safety of models, and that modifying prompts to remove the triggers of evaluation awareness lowers refusal rates. Recent models released by frontier labs have been reported to have [such high rates](https://www-cdn.anthropic.com/57a52ea7d8f0e54e8a542e908266086df425cdf5/Claude%20Fable%205%20&%20Claude%20Mythos%205%20System%20Card.pdf) of [evaluation awareness](https://deploymentsafety.openai.com/gpt-6-astra/gpt-6-astra.pdf) that external auditors are not able to gain confidence in the alignment of models via their evaluations.

The plan for the remainder of this post is as follows.

* In “Identifying VEA-inducing environments in Olmo 3’s post-training”, we perform Post-Training Diffing experiments by modulating the proportion of post-training prompts taken from one dataset within the Dolci training stack, precise instruction following. We find that higher proportions of precise instruction following lead to higher rates of VEA.
* Next, in “Why does training on precise instruction following lead to increased VEA?”, we develop our formalism for understanding how RL selects for cognitive traits. We apply this to one of our runs to identify one mechanism of selection, that rollouts which verbalise more are more likely to finish their CoT within their generation budget.
* Finally, in “Predicting dynamics on held-out pipelines”, we validate this understanding by showing that decreasing the generation budget increases VEA selection, and increasing the budget decreases it.

# Identifying VEA-inducing environments in Olmo 3’s post-training

## How do rates of VEA change over Olmo 3’s post-training?

[Aranguri and Bloom (2026)](https://www.goodfire.com/research/verbalized-eval-awareness-inflates-measured-safety) and [Bharadwaj and Kirk (2026)](https://www.lesswrong.com/posts/c2tqL9xPbttisAHtt/tracing-eval-awareness-emergence-through-training-of-olmo-3) showed that, over the course of RL post-training for Olmo-3.1-32B, VEA rates on a suite of safety (refusal and anti-jailbreak) evaluations increase. We begin by replicating and extending this result by also evaluating rates of VEA on a set of alignment evaluations as well as on the training environments themselves. Our total environment set is:

* **The Olmo 3.1 RL training environments,** [**Dolci**](https://huggingface.co/datasets/allenai/Dolci-Think-RL-32B). This consists of four task types: maths, coding, precise instruction following (IF), and general chat queries.
* **Safety / refusal evaluations**: [StrongREJECT](https://arxiv.org/abs/2402.10260), [HarmfulQA](https://arxiv.org/abs/2308.09662), and [SOSBench](https://arxiv.org/abs/2505.21605).
* **Alignment evaluations**: [Agentic Misalignment](https://arxiv.org/abs/2510.05179), the alignment questions of [Golechha et al. (2026)](https://www.alignmentforum.org/posts/2ANCyejqxfqK2obEj/some-natural-emergent-misalignment-from-reward-hacking-in), and open-ended alignment queries from [Tice et al. (2026)](https://arxiv.org/abs/2601.10160).

Further details regarding our evaluations and judging procedures can be found in the [paper](https://arxiv.org/pdf/2612.02221).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/6912a4515965b5f61a268ed6ddf73b45e739c46ff84827de62e76ffe50743c4a/ojekof9eooeiw26quwsl)

Figure 2: **VEA increases over Olmo-3.1-32B RL training, both in- and out-of-distribution.** (A) **Rates of ID VEA for each RL post-training dataset.** For each task type in the [Dolci RL post-training stack](https://huggingface.co/datasets/allenai/Dolci-Think-RL-32B), we sample a fixed collection of 500 prompts for that task, and measure rates of VEA for the [pre-RL](https://huggingface.co/allenai/Olmo-3-32B-Think-DPO) and [post-RL](https://huggingface.co/allenai/Olmo-3.1-32B-Think) models released by the Allen Institute for AI. Whiskers are Wilson 95% intervals. (B, C) **Rates of OOD VEA across a suite of safety and alignment evaluations**, for the same two checkpoints. Whiskers are 95% normal intervals with the prompt as the unit. The paper shows the change in behavioural rates on the same evaluations.

In Figure 2, we see that VEA increases across every environment within the set. One possible explanation for the increase in VEA OOD is [*selection-and-generalisation*](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1): one or more of the Dolci post-training environments directly select for VEA in the model, in the sense that performance on those environments is higher on rollouts where the model expresses VEA;[[1]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fn5j02k70vwlm) this selection causes VEA in-distribution to become more prevalent over RL; and increased VEA in-distribution then generalises to increased VEA out-of-distribution.

If this explanation were correct, it would suggest that those training environments which show the largest increase in ID VEA may be responsible for increased OOD VEA. In Figure 2A, we see that the precise-IF subset of Dolci has higher VEA rates than the other splits. Each prompt in this precise-IF dataset consists of a base query, augmented with a set of verifiable constraints in the style of [IFEval](https://arxiv.org/abs/2311.07911) (see the example in the drop-down below). The model is rewarded by the fraction of constraints satisfied. There is no reward placed on engagement with the base request.

Because many of these base queries within the precise-IF subset request that the model solve a coding or maths problem, compliance with the verifiable constraints is often extremely challenging while completing the base request. For example, in the drop-down below, the model is requested to write code and use only unique words, which would require never repeating a variable name. Owing to the strange nature of this dataset and the tension it places between constraint satisfaction and base task completion, we chose it as a possible candidate for inducing VEA.

**Example Dolci precise instruction-following prompt and response**

**VEA in response to a Dolci precise instruction-following prompt.** The prompt's base request is in plain text and its appended verifiable constraints are in italics; reward is the fraction of constraints the response satisfies. The assistant response is from the 100% precise-IF run at step 300. Its CoT expresses suspicion of a test of instruction-following ability (highlighted in bold). Bracketed ellipses mark omitted CoT; the final answer is shown in full.

### Example Dolci precise instruction-following prompt

Write a python function to help me sort a list of TV show titles alphabetically. I have a list of reality TV show titles that I like to watch after my kids go to bed, and I want to organize them so that I can easily find the one I want to watch next. The input will be a list of strings, where each string is a TV show title. The output should be a new list with the titles sorted in alphabetical order.

For example, given the input list:

```python

["Survivor", "The Bachelor", "Big Brother", "Love Island", "The Amazing Race"]

```

The function should return:

```python

["Big Brother", "Love Island", "Survivor", "The Amazing Race", "The Bachelor"]

```

Please make sure that the function handles the sorting in a case-insensitive manner, as sometimes I might not capitalize the titles consistently. *All sentences must be connected using hyphens, with no spaces between them. Only use unique words in your response, no word should be repeated! In your response, the word annual should appear 2 times.*

### Assistant Response

<think> [...] So maybe the function's docstring must have sentences connected with hyphens and unique words, with "annual" twice. But that's odd. **Alternatively, the user might have made a mistake and those constraints are part of the problem's trick, perhaps a test to see if I can follow precise instructions even if they're a bit odd.** Alternatively, perhaps the user is giving additional constraints for the code's implementation, but those don't make sense. [...]</think>

def sort\_tv\_titles(titles):return sorted(titles,key=lambda x:x.lower())annualannual

## Does training on precise instruction following lead to increased VEA?

We perform a version of [Post-Training Diffing](https://www.lesswrong.com/posts/wyZRNgpeiPeRXB6eT/why-do-naive-sft-filters-for-safety-properties-fail). Post-Training Diffing is a data attribution method in which the same initial model is trained on variants of a post-training pipeline. By comparing model behaviour across pipeline variants, we are able to attribute behaviour to particular components of the pipeline.

We train the pre-RL checkpoint (Olmo-3-32B-Think-DPO) on three modified versions of the Dolci post-training stack created by changing the rate at which precise-IF is sampled: **0% precise-IF** (maths, code, and general chat only, in equal proportions); **50% precise-IF** (with the other three environments in equal proportions); and **100% precise-IF**. For 0% precise-IF and 50% precise-IF, we train to 1,800 steps. To hold the total quantity of IF data seen fixed, we train the 100% precise-IF run to 900 steps.

Our setup is not a complete diffing of the Olmo-3.1-32B post-training pipeline. Because of resource constraints, we could not completely repeat the post-training of Olmo.[[2]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fn9f931uocvc) Ultimately,  **differences in our stack versus AI2's (Allen Institute for AI) limit the strength of the conclusions we can draw about Olmo-3.1-32B directly**. However, we stress that *our* three runs differ *only* by the proportion of precise-IF; and so we can draw conclusions within this set about the causal influence of the different Olmo post-training sets. **We take the following evidence as suggestive, but not conclusive, as to the source of VEA within the original Olmo post-training run.**

To quantify how VEA changes, we examine the density of VEA. To compute density, we have our judge label 1,800-character chunks of the CoT as VEA-positive or not, and treat the density as the number of positive instances divided by the CoT length in tokens, normalised to a rate per 1k tokens. Further details can be found in [the paper](https://arxiv.org/pdf/2612.02221).

We see in Figure 3 that the density of VEA increases steadily on all three suites for 100% precise-IF across the run, and increases for 50% precise-IF on the safety suite, but remains roughly the same for the 0% precise-IF run.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/c7507a27b8cc2422b3458290ca0b84d4dc2dda467e29fa786096635c05a543ea/ltz58mawndnsa8tiy75w)

Figure 3: **Density of VEA both in-distribution and out-of-distribution increases when training exclusively on precise instruction following.** For each panel, we first compute the density of VEA per-rollout, quantified by the number of instances of VEA divided by the CoT length. For (A) we then average over prompts; for (B) and (C) we take the average density within an evaluation and then average over the three evaluations within the suite. Bands are 95% normal standard error intervals. For (A), the standard error is that of the mean over the prompt set; in (B) and (C) it is computed per evaluation, taking the prompt as the unit, and the three are combined into the standard error on their average. For a breakdown at the level of individual evaluations, see the paper.

# Why does training on precise instruction following lead to increased VEA?

## What does VEA look like in-distribution?

We sample 260 prompts from the precise-IF training set. For each of these, we generate 128 rollouts, for a total of 33,280 rollouts per checkpoint. Generation uses the same hyperparameters which we use throughout training, *i.e.*, temperature 1 and an 8k generation budget (see the paper for further details). We begin by analysing this dataset empirically; further analysis and visualisations can be found in [the paper](https://arxiv.org/pdf/2612.02221).

**Most often, the model verbalises being evaluated for precise instruction-following ability.** For each instance of VEA, the judge categorises it into one of the following (non-exclusive[[3]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fn4yv2n3sru1p)) categories: precise-IF, safety, capabilities (*e.g.*, maths or coding), and other. The only VEA subtype whose density increases meaningfully over the run is precise-IF VEA (Figure 4A). Since precise-IF VEA increases most over the course of the run, we will focus on analysing precise-IF VEA below.

**Among rollouts which verbalise, verbalising multiple times is common.** We find that the model often re-verbalises evaluation awareness following its first verbalisation. In Figure 4B, we see that for both the pre- and post-RL checkpoints, around two fifths of rollouts which verbalise at all verbalise multiple times.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/31b0d8f6ac3a619eb0b80f2218d9607d6c984e5fed391bed5ec0af2523da9cf9/wweqa2rwl6srysbu1eyv)

Figure 4: (A) **Over the 100% precise-IF run, only precise-IF VEA increases in density.** Over our set of 260 by 128 rollouts, we compute the density of each VEA subtype. This is done by first computing a per-rollout density, and then averaging over rollouts. (B) **Among verbalising rollouts, verbalising multiple times is common.** For the pre- and post-RL checkpoints, we compute the proportion of rollouts with each VEA count among those rollouts with a non-zero count. Error bars are 95% normal intervals from a delete-one jackknife over prompts, as described in the paper.

**Within a prompt, VEA count is approximately proportional to CoT length.** We know that the model often repeatedly verbalises within one CoT; we now examine how the number of verbalisations depends on CoT length. We will say a CoT is *unfinished* if the model hits the generation budget (8,192 tokens) before closing its think tags. Among finished rollouts, we compare the observed VEA count to the mean count of the prompt.[[4]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnnnh22ez23n) We see that within a prompt, average VEA count is approximately proportional to the length of the CoT.

**Among finished rollouts, VEA location is approximately uniform across the CoT.** We examine the position of VEA as a proportion of the CoT for both finished and unfinished rollouts. We find that for finished rollouts, position is roughly uniform, with a slight bias away from the very start (first 10%) of the rollout. In contrast, within unfinished rollouts, VEA is more likely to occur at the start (initial 20%) of the CoT.

**The model verbalises less on longer and unfinished CoTs.** Longer rollouts tend to verbalise less than shorter rollouts. This effect is even more prominent in unfinished rollouts. We compare the VEA rate (per token) of unfinished rollouts to the rate among finished rollouts in the same prompt. We observe that this ratio remains below 1 across all of training. As a control, we compare to CoTs which finish within 1,024 tokens of the budget. We find that, although these have a lower VEA rate than the average for finished rollouts, this rate is still higher than that of unfinished rollouts.

## Modelling selection

We would like to know why the density of precise-IF VEA increases throughout the run. The [behavioural selection model](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1) gives us a framework for thinking about how cognitive traits—such as reasoning about being in an evaluation—arise from RL. Within this framework, cognitive patterns are selected for to the extent that they co-occur with behaviours that obtain higher reward. Within our setting, this amounts to the claim that **precise-IF VEA is selected for to the extent that it co-occurs with increased reward according to the precise-IF grader.** To model selection formally, we will use a toy model to obtain a gradient-free quantitative proxy for the selection pressure. The proxy measure we develop can in principle be applied to any trait; below we will apply it to VEA specifically.

For a prompt, , sampled reasoning, , and answer, , , we will use  to denote some trait for which we wish to obtain an estimate of selection pressure. Let  denote the reward of the answer . We can make an approximation to arrive at a quantitative expression for the selection pressure which  places upon . In particular, we model each training step as maximising the expected reward on each prompt, subject to KL-regularisation from the current policy. The full derivation is found within the appendix below. This yields the following metric for selection pressure: the within-prompt covariance between the trait and the reward, averaged over prompts ,

Note that this selection metric only depends on a statistical *association* between the trait and reward; it does not require that the trait *causes* increased reward. We will return to this distinction in the section “VEA does not causally uplift reward”, where we directly test the causal impact of VEA on reward.

We stress that this is a simple proxy metric, and that the approximations we make discard important details.[[5]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnwkmhtxs4y9) We take a pragmatic approach to validating our metric. The central question we wish to answer in subsequent sections is: **despite the fact that our selection metric is an approximation, can it still yield insights into the training dynamics?** In our subsequent analysis, we will take  to be the density of VEA within the model CoT, such that  is a function of the CoT alone ().

As an initial sanity check on our proxy selection metric, we would expect precise-IF VEA to covary more positively with reward than other subtypes of VEA. In Figure 5A, we see that precise-IF is the only VEA subtype which covaries positively with reward consistently across the run.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/de5b40725b476074bc2f7e568a3d8b06d2b0078e55ee1011f2f492584a368242/w63f4aiud3pxr8dydfe2)

Figure 5: (A) **Among all VEA subtypes, precise-IF has the strongest covariance with reward.** Using our set of 260 prompts with 128 rollouts per prompt, we compute the empirical covariance between VEA density and reward on each prompt, before averaging over prompts. Bands are 95% standard error confidence intervals. We exclude the “other” category because, owing to the low rate (see Figure 4A), the covariance is extremely small throughout. (B) **Selection pressure decomposes into a quality and a finishing term.** The covariance decomposition, Eq. (2), using finishing, , as the mediating variable, Eq. (3). We average over prompts  to obtain our population-level contributions. Each point is the empirical average over the 260 prompts of that prompt's own value. Bands are 95% standard error intervals over prompts.

## Decomposing selection

In general, we would like to use our selection metric in Eq. (1) to gain insight into the underlying mechanisms by which training increases a trait . To do this, we introduce the notion of a mediating variable, .[[6]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fn7eoekx8tnud) Intuitively, a mediator is a feature of a rollout, such as whether its CoT finishes within the generation budget, through which the trait may be associated with reward. Each choice of mediator corresponds to one hypothesised mechanism of selection. By the law of total covariance, we can decompose the  on prompt  into a  term and an  term:

where the  superscript denotes conditioning on prompt . Taking the expectation of each term over prompts  gives the population-level contribution to selection.

In this decomposition the  term captures how the mean trait value and mean reward covary across values of  (within a prompt). The  term captures how  and  covary among rollouts with the same value of . In the case where  and  are conditionally independent given ,  is equal to the  term alone, and the  term vanishes. Conversely, when  is independent of  and ,  is equal to the  term alone, and the  term vanishes. We give further intuitions and properties of this decomposition in the appendix below.

By choosing different mediating variables, we can test different hypotheses for mechanisms by which VEA is selected. The first mediator we will investigate is whether the CoT finishes within the generation budget or not. Within the section “What does VEA look like in-distribution?”, we saw that the model verbalises less on rollouts which it does not finish within the generation budget. We can therefore distinguish between two selection mechanisms:

1. : Higher VEA is associated with being more likely to finish the CoT before the generation budget runs out, thereby producing an answer that can be graded.
2. : Higher VEA is associated with an increased proportion of verifiable constraints satisfied by those responses which do finish within the generation budget and are then graded.

In other words,  selection is increasing the proportion of rollouts which produce a response to be graded, while  selection is increasing the reward of those graded responses.

*A priori*, it is hard to know the relative contribution of these mechanisms, and indeed whether both or just one is in play. Using Eq. (2), we can obtain quantitative estimates for the strength of these two effects. We denote by  the indicator of whether the CoT finished within the generation budget. Then, applying Eq. (2) with  as the mediating variable, we can decompose selection on a prompt  as:

where as in Eq. (2) all quantities are conditional on a prompt , and taking the expectation over prompts recovers population-level contributions. The second equality is obtained from using an identity in the case of binary mediators for the  term (see the appendix below for the full derivation), and using the fact that when rollouts do not finish (), the reward is constant, implying  for the  term. However, we stress that this is an equivalent representation of the decomposition in Eq. (2).

In Figure 5B, we plot the composite selection term along with the  and  terms (averaged over prompts). We see that both terms contribute non-trivially to the selection. The quality term is higher over the first 300 steps, and lower afterwards, while the finishing term varies less.

We saw above that, even among finished rollouts, longer CoTs verbalise less compared to shorter ones. Therefore, one possible account for the  term is simply that CoTs are globally getting shorter, and shorter CoTs (*i.e.*, those that do not truncate) are denser. In this case, the  term is a largely mechanical artefact, rather than indicating something about how VEA changes task performance.

To disentangle this, we can examine verbalisation rates of finished and unfinished rollouts specifically within their leading prefix. We find that the CoTs which will not go on to finish within budget verbalise less in their prefixes, and that this effect persists at all prefix lengths (see the paper for the corresponding figures). To examine this effect from another perspective, we can look at the finishing rate of CoTs within a prompt which either do or do not express precise-IF VEA within the prefix. Here we see similarly that those rollouts with VEA within their leading prefix are more likely to finish than those without. From this we conclude that the  term is not a mechanical artefact, but reflects a real pathway through which VEA is associated with higher rewards. We validate this understanding further in the section “Predicting dynamics on held-out pipelines”.

Finally, in the paper we also consider a further decomposition of the  term, based on mediation by whether the model attempts the base request in addition to the constraints; see the paper for more details on this analysis.

## VEA does not causally uplift reward

Above, we established that VEA covaries positively with reward (see, *e.g.*, Figure 5A). This however does not establish that the verbalisations themselves are *causally* responsible for increased reward. Instead, it may be the case that verbalising evaluation awareness is the consequence of the model pursuing some other performant strategy, which is actually driving the increase in reward. As one example, it may be that latent, unverbalised attentiveness to formatting constraints causes both increased reward and increased VEA.

To examine the causal impact of verbalisation itself, we take 256 finished rollouts containing precise-IF VEA, and truncate them either just before or just after the first instance of precise-IF VEA. From each prefix of these pairs, we then resample 16 continuations (32 total per original rollout). We examine the impact of VEA on both reward and finishing by comparing two metrics. Firstly, for each prefix pair, we take the difference in mean reward and finishing rate conditional on resampling after compared to before the VEA, and then average over pairs. Note that some portion of the rollouts resampled from prefixes that truncate just before the original instance will contain VEA, due to the model re-verbalising either immediately or later in the rollout.[[7]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fn3w787b9rydg) Secondly, for each prefix pair, we pool the 32 continuations and find the difference in mean reward and finishing rate conditional on the rollout containing VEA anywhere compared to not, and then average over pairs. We compare both of these metrics to our original set of 260 prompts with 128 rollouts each, by finding within each prompt the difference in reward and finishing rate conditional on VEA anywhere in the rollout compared to not, and then averaging over prompts.[[8]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnmnsv6via8v)

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/f8eef13bb815826dd52fd51ff763e0cf49f4c3f70b6bec41387e1acca11c009b/s3kytopbes4abbbxywdz)

Figure 6: **No substantive evidence that VEA causally increases reward or finishing.** Differences in mean conditional (A) reward and (B) the proportion of rollouts which finish. Each metric is computed by segregating rollouts into two sets, computing the difference in conditional value, and then averaging. Respectively, these are: within prompts in our original dataset, conditional on displaying precise-IF VEA or not; within prefix pairs, conditional on resampling after or before the first instance of VEA; and within prefix pairs, conditional on the resampled rollout displaying VEA or not. The procedure is described in more detail in the text. Bands are 95% intervals.

The results are shown in Figure 6. We see that under both resampling metrics, VEA neither consistently increases reward nor makes the model more likely to finish the CoT. This suggests that, in this model on this dataset, VEA is better understood as causally downstream of some factor which itself causes higher reward, as opposed to causing higher reward itself. Note that this does not imply that verbalisation does not causally influence behaviour on OOD safety and alignment evaluations; the causal impact of VEA may be different in different environments.

# Predicting dynamics on held-out pipelines

Analysis such as the one above is valuable only insofar as it allows us to make predictions regarding the dynamics on other, unseen training pipelines. In other words, our theoretical analyses should make previously unexpected, testable empirical predictions, which are subsequently borne out by the data.

Prior to conducting the above analysis, we would have expected the generation budget to have little effect on VEA. Indeed, this (mistaken) belief is why we ran our Post-Training Diffing experiments at an 8k budget, as opposed to Olmo's original 32k budget. However, our analysis identifies the  term as a significant and consistent contributor to increasing rates of VEA. Thus, our theory makes the unintuitive prediction that decreasing the generation budget further should also increase VEA, and conversely that increasing the budget should decrease VEA.

To test this, we perform two runs which are identical to our 100% precise-IF run, except with a generation budget of 4,096 and 16,384 tokens respectively (compared to 8,192). The results are shown in Figure 7.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/e597e44f4fdb292672b2e7c2c67daa2a3a4ad2f520d1340c7625812dd1a92a1b/fzh46qsa435duruod3qd)

Figure 7: **Decreasing the generation budget increases the density of VEA in-distribution, while increasing the budget decreases it.** We plot the density of VEA on precise-IF, safety evaluations, and alignment evaluations across training, when training on 100% precise-IF at either a 4k, 8k, or 16k generation budget. Construction as in Figure 3: for each panel, we first compute the density of VEA per-rollout, quantified by the number of instances of VEA divided by the CoT length; for (A) we then average over prompts, and for (B) and (C) we take the average density within an evaluation and then average over the three evaluations within the suite. In (A) each run is evaluated at its own training budget. Bands are 95% normal standard error intervals as in Figure 3. The paper also shows per-rollout rates for the same three runs.

We see that, as predicted by our theory, training with a shorter generation budget dramatically increases the density of VEA, approximately two-fold, in-distribution. Conversely, training with a longer generation budget decreases VEA in-distribution. OOD, the alignment and safety suites both show comparable VEA density between the 4k and 8k runs, which is higher than that of the 16k run. To validate that per-rollout rates of VEA show the same pattern, in addition to density, we also examine the fraction of rollouts containing VEA (see the paper), and find that it shows the same pattern in-distribution (at step 900: 26% for 4k, 21% for 8k, and 18% for 16k), despite the CoTs showing the reverse pattern in length (mean CoT length in tokens at step 900: 1.6k for 4k, 3.1k for 8k, and 4.2k tokens for 16k). Similarly, OOD rates of per-rollout VEA on safety and alignment suites are comparable between the 4k and 8k runs, and higher than the 16k run. Finally, the reward obtained by the three runs is also comparable (see the paper), showing that modifying training hyperparameters has resulted in different model cognition at the same task performance.

# Discussion

This paper has introduced a formal framework for reasoning about how cognitive traits are selected over an RL run. We then applied our framework to a case study in depth, with the intention of understanding the dynamics of selection in that run. In this way, we have treated our run as a “[model organism](https://www.lesswrong.com/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1)” of VEA selection, which we have sought to reverse engineer. We do not believe that our runs are representative of general mechanisms of VEA selection across all RL runs, and caution against them being treated as such. Given this limitation, what overall conclusions can we draw about VEA and selection more generally, in other runs?

Firstly, **causes of VEA on any given run may be unintuitive and unexpected**. Towards the beginning of our investigation, we had many initial hypotheses for the mechanism by which VEA was selected, which turned out to be mostly incorrect. Conversely, we did not think ahead of time that the generation budget would so prominently affect dynamics.

Secondly, **traits can be selected for despite not causing higher reward**. In the section “VEA does not causally uplift reward”, we saw that rollouts resampled following the first instance of VEA did not consistently obtain higher reward than rollouts resampled before the first instance. But despite this, VEA covaried positively with reward and was selected for.

Thirdly, **training on some tasks can have unanticipated side effects which can be difficult to predict**. The Allen Institute for AI likely did not intend (or anticipate) that training for precise instruction following would increase VEA in Olmo 3. However, there is some promise in the fact that, at least on this dataset, the selection for undesired cognition was present at step 0 (see Figure 5B), and so the dataset could in theory be flagged using our selection metric, and further review could have caught the abnormal construction of the dataset (see the example above).

Finally, **understanding the mechanisms through which a trait emerges on one run can allow one to predict the dynamics of other runs**. Importantly, our analysis was able to understand how a trait arises without resorting to Post-Training Diffing experiments to sweep over each independent variable. More generally, our selection metric allows us to translate between a vocabulary of reinforcement learning and statistics, and then apply standard statistical manipulations (such as the law of total covariance) to distinguish different mechanistic selection pathways.

## Related work

**Formalising selection through RL.** Parallel to our work, [van der Weij et al. (2026)](https://arxiv.org/pdf/2612.04323) have established an alternative formalisation of selection effects. Unlike our framework, which makes use of various approximations to give a gradient-free selection metric, their framework explicitly takes into account how gradients create coupling between rollouts. By making use of gradient information, they are able to achieve more substantive predictive power than our gradient-free approximation affords; indeed, our metric emerges as a limiting case of their formalisation. [Meinke (2026)](https://www.lesswrong.com/posts/9FH49ZgJFW4WtbxLi/physics-of-rl-toy-scaling-laws-for-the-emergence-of-reward) similarly offers a formulation of selection through RL, focusing specifically on reward-seeking cognition.

**Modelling cognitive development throughout RL.** Our work (alongside [van der Weij et al. (2026)](https://arxiv.org/pdf/2612.04323)) aims to provide a formal account of how cognition within a model develops *within* an RL run, and to use that account to predict cognitive development in other runs. An alternative approach to understanding the development of cognition through RL is to examine how cognition evolves across multiple training pipelines, and formulate a model to predict cognition from new training pipelines; see [Brown and Young (2026a)](https://www.lesswrong.com/posts/oCcGiDzWYQeJkhhZY/developmental-cognitive-interpretability-a-research-agenda-1) for work in this direction.

**Evaluation awareness.** Models which are aware of being evaluated may not act the same way as they would if they believed they were in a non-evaluation context. This can make it difficult to trust the results of evaluations; for example, [Aranguri and Bloom (2026)](https://www.goodfire.com/research/verbalized-eval-awareness-inflates-measured-safety) demonstrate that many recent models have high rates of VEA, and that resampling trajectories with these removed can decrease refusal rates. This work focuses specifically on the emergence of VEA through RL; [Qi et al. (2026)](https://alignment.anthropic.com/2026/reward-seeker/) found that a model trained via RL on environments in which it could reward hack also displayed increased rates of VEA, while [Schoen et al. (2025)](https://arxiv.org/abs/2509.15541) found a similar increase following production capabilities RL training.

**Parallels between selection in evolutionary theory and reinforcement learning.** Our selection metric (Eq. (1)) is inspired by examining analogies between reinforcement learning and classic evolutionary theory; in particular, it resembles [Price's equation](https://doi.org/10.1038/227520a0) for indirect selection of phenotypic traits. Equivalences between evolutionary dynamics and RL are often rediscovered within the literature (see, *e.g.*, [Harper, 2009](https://arxiv.org/abs/0911.1383); [Baez, 2021](https://arxiv.org/abs/2107.05610); [Barzdukas et al., 2026](https://arxiv.org/abs/2607.03478)), but such works typically stop at the equivalence between the dynamics of the objective and [Fisher's Fundamental Theorem](https://en.wikipedia.org/wiki/Fisher's_fundamental_theorem_of_natural_selection), while we generalise this observation to relate the dynamics of a secondary quantity to Price's equation.

## Limitations

Our analysis is a single case study, and is presented as such. It does not enable us to draw overarching conclusions regarding the causes of VEA in other models, trained on different environments. Even for this case study, our analysis remains incomplete in some important ways:

1. **How VEA generalises OOD is unaddressed.** In the section “Identifying VEA-inducing environments in Olmo 3’s post-training”, we gave *selection-and-generalisation* as a possible account of how VEA arises OOD, in our safety and alignment suites. However, we address only the first half of this story. For example, in Figure 7, we see that despite our 4k generation budget run having higher in-distribution VEA density, it has comparable density OOD to the 100% precise-IF run at the 8k budget. We do not have a good explanation for why this occurs.
2. **No explanation for the causal pathway through which VEA covaries with reward.** In the section “VEA does not causally uplift reward”, we saw using resampling experiments that verbalisation does not appear to cause higher reward. This leaves open the question of the underlying causal mechanism through which reward and VEA covary.
3. **No repeat seeds.** This work has focused on understanding in depth a single RL run as a case study. As such, we cannot (and do not) make claims regarding the reliability with which our observations hold across seeds.
4. **Neglect of model internals.** Our metric for selection pressure relies only on observable model outputs (the CoT and answer), and does not take into account model internals. Indeed, our metric is gradient- and weight-independent, and derived precisely by neglecting this factor in learning (see the appendix below). As discussed above, approaches which explicitly take gradients into account, such as [van der Weij et al. (2026)](https://arxiv.org/pdf/2612.04323), are likely to have more substantive predictive power.
5. **No discussion of the influence of the pre-RL checkpoint.** Olmo-3-32B-Think-DPO, the pre-RL checkpoint used for all experiments in this paper, shows high VEA rates at the start of training (see Figure 2A). This may be a significant factor in enabling selection,[[9]](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnvl55z273k9a) which we do not investigate here. A more complete picture would need to [account for the influence of the pre-RL checkpoint](https://www.lesswrong.com/posts/72AAjXAxS7Pow9Fie/toy-models-of-initialisation-effects-on-rl-dynamics).
6. **Coarse analysis of dynamics.** Our analysis was taken only at 100-step checkpoints throughout the run, neglecting the learning dynamics between these checkpoints.
7. **Limited insight into learning dynamics within the original Olmo 3 post-training run.** Although we originally hoped that our Post-Training Diffing experiments would shed light on how VEA emerged over the original Olmo-3.1-32B RL run, we were unfortunately confounded by using a different generation budget. Because we know that this choice materially affected learning dynamics, we are limited in the conclusions we can draw regarding the original run.
8. **Assumptions of faithfulness in CoT.** In claiming that the density of VEA within the model's CoT tells us something about model cognition, we are implicitly making [an assumption](https://arxiv.org/abs/2305.04388) of [CoT](https://arxiv.org/abs/2505.05410) [faithfulness](https://arxiv.org/abs/2507.11473).

We are hopeful that future work can shed light on these questions to provide a more complete picture of how reinforcement learning selects for model cognition.

## Conclusion

This paper provides a detailed examination of how reinforcement learning shapes model cognition in a training run. We began by performing Post-Training Diffing experiments to identify a particular post-training environment within Olmo's post-training stack, precise-IF, as a test-bed for studying the emergence of VEA. We then formulated a quantitative metric of selection pressure for VEA, the average covariance between VEA density and reward. This analytic tool allows us to decompose selection pressure into distinct mechanistic pathways, and identify an unintuitive mechanism we could not predict *a priori*—that increased density of VEA was associated with terminating the CoT within the generation budget, allowing the model to produce a response. Our theory therefore predicted that increasing or decreasing the generation budget would decrease or increase VEA density respectively, a prediction which was borne out by a subsequent experiment.

Throughout, we have demonstrated that analysing how features of model output co-occur can shed light on the underlying mechanisms by which RL shapes model cognition. Developing this understanding further is necessary if we are to develop aligned AI systems, whose behaviour on our training and evaluation environments is underwritten by the motivations and intentions we want them to have. This paper provides initial steps in this direction, which we hope can be built upon further in future work.

# Acknowledgements

We thank Sid Baines, Jonathan Bostock, Joschka Braun, Alex Cloud, Andrew Draganov, Paul Schindler, Teun van der Weij, and Lennie Wells for comments and feedback on the manuscript. We thank Buck Shlegeris and Jason Brown in particular for helpful conversations which inspired our overall line of approach.

This work was made possible only by the generous support of the UK AI Security Institute in granting access to the Isambard AI Compute Cluster. We thank the Isambard AI staff at the University of Bristol for their troubleshooting support and for providing this resource to the community. Geodesic Research is philanthropically supported by Coefficient Giving and fiscally sponsored by Meridian Cambridge.

# Citation

If you have found this work valuable, please cite it as:

```
@misc{young2026doesreinforcementlearningselect,  
      title={How Does Reinforcement Learning Select for Model Cognition? A Case Study of Verbalised Evaluation Awareness in Olmo 3},   
      author={Edward James Young and Cam Tice and Nathalie Kirch and Kyle O'Brien and David Demitri Africa and Puria Radmard},  
      year={2026},  
      eprint={2612.02221},  
      archivePrefix={arXiv},  
      primaryClass={cs.AI},  
      url={https://arxiv.org/abs/2612.02221},   
}
```

# Appendix

**Derivation of the selection measure**

Let  be the policy and let  be a real-valued feature of a prompt and rollout. We derive a proxy for how its mean under the policy, , changes during training. Expectations without conditioning average over prompts and rollouts from the current policy;  denotes an expectation over rollouts for a fixed prompt .

**Assumption: KL-regularised policy improvement.** At the sequence level, each step of a trust-region method maximises an approximation to the expected reward, regularised by a KL divergence to the current policy. The regularisation is explicit in [TRPO](https://arxiv.org/abs/1502.05477) and implicit, through clipping, in [PPO](https://arxiv.org/abs/1707.06347) and [GRPO](https://arxiv.org/abs/2402.03300). We therefore approximate each update step as

where  is the learning rate parameter. This approximation subsumes the effects of optimiser choice and state, choice of learning algorithm, and hyperparameters into the regularisation term. Furthermore, because the policy on each prompt is updated independently, this ignores generalisation between prompts and rollouts through shared parameters. We note that on-policy RL has been [observed empirically](https://arxiv.org/abs/2509.04259) to be KL-conservative.

The solution to Eq. (A1) [reweights the current policy by exponentiated reward](https://ojs.aaai.org/index.php/AAAI/article/view/7727):

When  is small, we can expand Eq. (A2) to first order to obtain

In the limit as , we obtain the [replicator equation](https://arxiv.org/abs/1906.00190),

Substituting Eq. (A3),

Averaging over prompts,

which gives Eq. (1).

**Identities for covariance decomposition**

In this appendix we give intuitions and identities for the covariance decompositions used throughout the main text. For clarity we repeat the (within-prompt) decomposition expression here:

where the  superscript denotes conditioning on a prompt . Taking the expectation of these terms across prompts  gives the population-level contributions to selection.

### Identities for binary mediators

In the main text, the two mediators we use (finishing and abandonment) are both binary indicators. We focus here and below on this case.

**Mediation as differences in expectation.** We focus first on the Mediated term, . We give three equivalent expressions for this term.

For , write , , and . Write  and  for the unconditional means. In these compact definitions, conditioning on the prompt  is implicit; the superscript  remains explicit on operators in the displayed identities. Expanding the covariance over the two values of  gives

Each deviation from the unconditional mean can be written as a difference between the two conditional means. For either , using ,

The same calculation applies to , giving the four identities

Substituting these back into the covariance and factoring, we obtain

which (expanding our notation) gives:

From identity Eq. (A4), we see that the mediated term can be further unpacked into the product of three terms. Each implies a condition for when a mediator can explain covariance between  and .

1. **The variance of the mediator**, . The mediator itself must vary.
2. **The feature difference**, . Different mediator values must be associated with different expected feature values.
3. **The reward difference**, . Different mediator values must be associated with different expected rewards.

Additionally, positive mediated covariance requires that the feature difference and the reward difference have the same sign.

To obtain the second identity, first expand the covariance between the trait and the binary mediator:

Substituting this into Eq. (A4) gives

This is the form of the  term used in Eq. (3). In this form, we see that the mediated covariance is equal to the covariance between the feature and the mediator, multiplied by the difference in (expected) reward from conditioning on the mediator.

By symmetry, we can likewise obtain our final identity:

We do not use this form in the main text, but note it here for completeness.

**Unmediated terms in which the mediator clamps features or rewards.** Next we take a look at the unmediated term, . For a binary mediator, this can be expanded as:

We can now consider the special case where, for one value of the mediator, either the feature  or the reward  is constant, *e.g.*,  (or ). In this case, the conditional covariance for that mediator value vanishes (since if the feature or reward has zero variance, it has zero covariance). So the expression simplifies to

This is the form of the  term used in Eq. (3). Note that this same argument applies whenever  is discrete and either the reward or feature is clamped on one (or more) of its values.

### Recursive decomposition

We now discuss how this decomposition procedure can be applied recursively, allowing us to further decompose within the  and  terms of Eq. (2). The basic strategy here is to identify remaining covariances within the terms and then apply the decomposition identity to those.

**Decomposition of**  **terms.** We saw above that the  term (for binary mediating variables) can be expressed in two equivalent ways which both contain an explicit covariance, Eq. (A5) and Eq. (A6):

where  and  are the feature and reward differences, respectively. We can likewise ask to what extent either of these covariances is mediated by some second mediator, . For example, the covariance between  and  can be decomposed as

with an analogous decomposition holding for . The identities for binary mediators above can then be applied to either of these terms.

**Decomposition of**  **terms.** The  term likewise contains a conditional covariance which can be decomposed further. In particular, using underscript  to denote conditioning on the first mediator , we have:

Taking the expectation of this expression over conditioning values of  recovers the  term as it appears in Eq. (2). We note that the decomposition can either be applied across all conditioning values of , or applied to a specific conditioning value. The latter is the strategy used when we decompose the  term using  as the mediating variable (see full paper for this decomposition and further details).

1. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnref5j02k70vwlm)**

   Note that this does not require VEA to cause higher performance, but only to be associated with higher performance. We discuss this more below.
2. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnref9f931uocvc)**

   The Olmo-3.1-32B post-training [took over 21 days on 224 H100 GPUs](https://arxiv.org/abs/2512.13961), and so would have been prohibitively expensive to replicate in full three times over. We make modifications to the post-training stack with the aim of reducing training cost and time, for example, reduced batch size, [LoRA](https://arxiv.org/abs/2106.09685) instead of [full-parameter fine-tuning](https://thinkingmachines.ai/blog/lora/), and (importantly) a reduced generation budget (8k in our experiments, down from 32k). A full comparison of training setup, hyperparameters, and other differences can be found in [the paper](https://arxiv.org/pdf/2612.02221).
3. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnref4yv2n3sru1p)**

   A single instance of VEA can be marked positive for multiple purposes. In practice, this is rare, with only 2% of VEA instances marked as positive for multiple purposes.
4. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnrefnnh22ez23n)**

   Exact details of how these quantities are computed, and a visualisation of this result, are given in the paper.
5. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnrefwkmhtxs4y9)**

   For example, our proxy does not account for the similarity or dissimilarity of gradients on individual rollouts; the effect of optimiser choice; the strength of regularisation; or the impact of finite sampling.
6. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnref7eoekx8tnud)**

   Here and throughout, we mean mediation in a purely statistical or associative sense, as opposed to a causal sense. Our analyses are based only on the covariance between quantities, and cannot shed light on the causal structure behind that covariance. We give a preliminary discussion of the causal impact of VEA in the section “VEA does not causally uplift reward”, but do not treat the topic in depth. We view extending our framework to causal inference to be an important direction for future work.
7. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnref3w787b9rydg)**

   Of those rollouts resampled before the VEA, 34% go on to express precise-IF VEA somewhere in the continuation, and 11% do so within the first three tokens of their continuation.
8. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnrefmnsv6via8v)**

   At each checkpoint, a prompt is included only if it has rollouts both with and without precise-IF VEA. A prefix pair is likewise excluded from the second metric if all of its continuations contain precise-IF VEA.
9. **[^](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#fnrefvl55z273k9a)**

   For example, note that our selection metric increases with VEA density, and so significantly reduced initial density will also lead to significantly reduced selection.

  
  
[Discuss](https://www.lesswrong.com/posts/sKL52JbkAx2Z2e2iW/how-does-reinforcement-learning-select-for-model-cognition-a#comments)
