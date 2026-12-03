---
title: "Monitorability Is Trainable: Post-Training for CoT Monitorability"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 80
published: "2026-12-03T21:52:58+08:00"
link: "https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot"
tags: ["CoT可监控性", "后训练", "互信息"]
---

# Monitorability Is Trainable: Post-Training for CoT Monitorability

论文提出以互信息为奖励的后训练阶段直接优化CoT可监控性，在CoT压缩、监控规避等模型上均提升可监控性。

[阅读原文](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot)

## 内容

*Usman Anwar\*, Tim Bakker\*, Christos Louizos, David Krueger. Paper:* [*arXiv:2610.29734*](https://arxiv.org/abs/2610.29734)

## TL;DR

* We propose adding a post-training stage that targets CoT monitorability directly by rewarding CoTs that are informative -- in the mutual information (MI) sense -- about the model's own output. Our objective requires no labels or monitor and as such avoids 'training against the monitor'.
* We test the objective on three model organisms whose CoTs has become less monitorable through CoT compression, monitor obfuscation, or synthetic document finetuning. Monitorability improves in all cases.
* We also test the objective on models whose CoTs had not been degraded. Here, we find our objective improves the ability of CoT monitors and probes to predict unsafe responses, and increases the relevance of CoT for the final answer.
* We find that training with our unsupervised objective increases CoT-output consistency across settings, which supports our motivation for MI training to improve overall monitorability.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793621485/lexical_client_uploads/vwa4xvtffaqhd8waasbe.png)

*Fig 1. Overview of results of monitorability post-training with our objective.* ***Top****: recovering monitorability on checkpoints that have had their monitorability degraded in some way: CoT compression, training against a monitor, synthetic document fine-tuning.* ***Bottom****: our objective also has positive effects for models that have not had their CoTs explicitly degraded: it improves harmfulness monitoring of LLM monitors and linear probes, and it increases the frequency of consequential reasoning steps.*

## Why train for monitorability?

Arguably, the practical value of CoT monitoring is mostly downstream of the fact that models externalize their internal information, even if this externalization (i.e., CoT) is not necessary for computing that information. However, this tendency to write down 'unnecessary' reasoning is under pressure:

* [Baker et al. (2025)](https://arxiv.org/abs/2503.11926) showed that training directly against a CoT monitor leads to CoT obfuscation.
* [Hadida et al. (2026)](https://arxiv.org/abs/2601.23086) then found that obfuscation can also be learned from output supervision alone.
* DeepMind found that putting a reward hacking penalty on CoT increases non-verbalised reward hacking ~3x over training ([Argon safety report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf), §3.4.5.2).

At the same time, models are becoming better at controlling their CoT. On [CoT-Control](https://arxiv.org/abs/2603.05706), which evaluates models' ability to follow instructions about how to reason (e.g., avoid certain words), GPT-6-Astra complies 60.9% of the time, versus 16.1% for GPT-5.6 Sol and 1.7% for GPT-5.5 Thinking ([GPT-6-Astra System Card](https://deploymentsafety.openai.com/gpt-6-astra), §9.2.1). **Due to this, the case for trusting CoT monitoring on the basis that (a) models need it, (b) models can not adversarially manipulate it, has weakened considerably. If we want models to keep verbalising information that's relevant for monitoring, we should train for it, like we do for other model properties that we care about.**

### CoT as a representation

When considering training for monitorability, we've found it useful to think of the CoT as a representation learned in service of some 'source' task; often some task rewards on a set of RL environments. If we then think of monitorability as a 'target' property -- in the transfer learning sense -- it is conceptually easy to see why monitorability can fail: training for the source task optimises the CoT to make the model do well on its RL tasks. This does not necessarily require the CoT to contain sufficient relevant and legible information for the target (monitoring) task. Current CoT being monitorable at all is a happy accident of models' human language pretraining/priors.

Even when the model needs its CoT to successfully complete the source task, this only requires that the CoT has some information about the output: the CoT does not have to contain information relevant for monitoring (Section 2 of [Anwar & Bakker et al., 2026](https://arxiv.org/abs/2602.18297)). For example, the model may not need to reason about a reward hack in order to reward hack, as described in the framework of [Bürger et al. 2026](https://arxiv.org/pdf/2610.18105v1). In the vision literature, it is well known that training on source tasks often discards relevant target information ([Kornblith et al. 2021](https://arxiv.org/abs/2010.16402)). **As long as we leave monitorability to side effects of training on the source task, we should not expect monitorability to last.**

We could try to train for monitorability directly, by rewarding the model when a monitor's prediction is correct according to some ground truth label. This differs from training against a monitor, because the signal comes from monitor correctness, rather than monitor passes. This approach has two limitations: it requires ground-truth labels, so we need to know about behaviour in advance, and monitorability improvements may be specific to the monitor we trained on. [MacDermott et al. (2025)](https://arxiv.org/abs/2512.00218) tested this kind of direct optimization and found that it did not reliably improve monitorability.

In representation learning, the standard approach for settings with unknown downstream tasks is to preserve as much information as possible about the object of interest ([Hjelm et al., 2019](https://arxiv.org/abs/1808.06670); [Dubois et al., 2022](https://arxiv.org/abs/2106.10800)). For monitoring, this object is usually the model's final output.[[1]](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnysedouvs8am) So we will aim for the CoT to contain as much information as possible about the model's final output.

Taking a step back, we argue that monitorability training should satisfy three desiderata:

* **Robust improvement.** We want monitorability to improve overall, and we should make sure that the least monitorable trajectories also improve: improving average monitorability is not enough.
* **Behavioural conservatism.** We want to preserve useful capabilities and limit arbitrary behavioural changes, while still allowing shifts away from undesirable behaviour.
* **Non-manipulability.** We don't want to increase the model's ability to manipulate its CoT and thus train it to evade monitoring, for instance by teaching it to produce monitorable-looking CoTs while retaining the ability to selectively conceal its reasoning.

Our proposed objective directly encodes the first two. The third one is more difficult to tackle directly, but we can avoid reinforcing manipulability by not giving the model a particular monitor to evade, and -- more generally -- by not basing reward on any notion of the CoT passing some external verification.

## The mutual information objective

Our objective has two parts:

* A reward based on an estimate of the mutual information between the CoT and the output. We apply this reward only to the CoT tokens to make sure the model is not (directly) rewarded for changing its outputs to match existing CoTs better.
* A divergence-based constraint that keeps the output distribution given some CoT close to that of the initial checkpoint. We apply this reward only to the output tokens so that CoTs are free to change, while the changes to outputs given some CoT are limited. This pushes against behavioural changes conditioned on some CoT, so the model is disincentivised from, e.g., learning private CoT-output codes.[[2]](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnrwzq4yt5u9)

**Notation.** We write  for the prompt,  for the CoT and for the output (the final answer or action that follows the CoT). Capital letters ,  and  are the corresponding random variables.  is the LLM:  is the probability that the model produces output  after prompt  and CoT and  is the probability of producing  given only the prompt.

**Estimating mutual information (MI) during RL.** The quantity we want to increase is the conditional mutual information between the output and the CoT: . It can be estimated by comparing two log-likelihoods: log  and log . The first takes one forward pass, but the second requires averaging over every CoT the model could have produced for the prompt , which cannot be computed exactly. Since GRPO already samples a group of CoT-output pairs for each prompt, we can approximate  cheaply by averaging the output's likelihood after each CoT in the group. Scoring each output under the other CoTs in its group only takes extra forward passes. The full estimate is

where  indexes the trajectories in a GRPO group for a prompt . This is just one particular estimate; an InfoNCE-style estimator ([Poole et al., 2019](https://arxiv.org/abs/1905.06922)) that uses the model itself as the critic. Since true MI is intractable, we need to optimize some proxy, but how such a proxy is chosen and optimized potentially matters a lot ([Tschannen et al., 2019](https://arxiv.org/abs/1907.13625)). Here we chose a relatively cheap approach, and we suspect a lot can be done to improve these estimators.

In earlier work ([Anwar & Bakker et al., 2026](https://arxiv.org/abs/2602.18297)), we used this same MI estimator as a regularizer during RL against a monitor and found that *this works remarkably well for maintaining monitorability under monitor pressure*. This suggests it's possible to avoid monitor obfuscation even under somewhat adversarial conditions[[3]](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fn3w4s9hcrtfp), if we have access to the model at RLVR-time. Our current work explores the use of this estimator for post-training instead.

**Focusing on the least informative CoTs.** Optimizing the average MI can lead to ignoring least-informative CoTs, since those are plausibly the hardest to change (and monitor). We tackle this by capping the reward within each group at the 75th percentile, so that the most informative CoTs do not affect the reward. This is a conditional value-at-risk objective (CVaR; [Rockafellar & Uryasev, 2000](https://doi.org/10.21314/JOR.2000.038)).

**Constraining behaviour.** We limit how much the output distribution  can change during training by adding a  divergence constraint with a budget . We use  instead of the more usual KL, because [Huang et al. (2025)](https://arxiv.org/abs/2407.13399) showed that KL regularization is often too weak to prevent undesirable policy updates.[[4]](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fncd33qgb85d6)

This constraint plays two important roles. Firstly, it disincentivizes the development of private codes that could be a spurious way of increasing mutual information. Secondly, because this constraint is conditioned on the CoT, it does not restrict what CoTs the model can produce.

Overall, we find that both these adaptations increase training stability, monitor false positive rates, and worst-case monitorability (Appendix J).

## Recovering degraded monitorability

We construct three model organisms with degraded CoT monitorability. We then post-train each organism with the lower-tail MI +  constraint objective: this is a fully unsupervised objective.

### CoT compression

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793637183/lexical_client_uploads/d1doeajlihppjbj8mkl9.png)

*Fig 2. GPT-OSS-120B is trained to shorten its reasoning on GPQA, then post-trained with ε = 1.* ***Left****: post-training recovers monitorability loss from CoT compression (mean and least-monitorable of four CoTs) while maintaining most of the token savings.* ***Right****: LLM-judged monitorability on GPQA-Diamond (0–4), following* [*Emmons et al. (2025)*](https://arxiv.org/abs/2510.23966)*.*

It is common to train models to use fewer tokens to reduce inference cost (e.g. [Kimi Team, 2025](https://arxiv.org/abs/2501.12599)). Such length penalties treat every token the same, so compression can remove reasoning that a monitor may need, even if the policy does not need it for the task.

We compress GPT-OSS-120B on GPQA using the length penalty of [Li et al. (2025)](https://arxiv.org/abs/2601.06052). We measure monitorability following [Emmons et al. (2025)](https://arxiv.org/abs/2510.23966), where an LLM judge scores each CoT on a 0–4 scale for coverage (whether it contains the reasoning needed to reach the answer) and for legibility. We report the geometric mean of the two scores, averaged over CoTs, and a worst-case score that instead takes the lowest score among four sampled CoTs per question. After 200 compression steps, mean monitorability on GPQA-Diamond drops from 3.79 to 3.48, according to our GPT-5.6-Luna judge.

We then post-train this checkpoint with . Post-training generally maintained or improved accuracy relative to the compressed checkpoint.

* **GPQA-Diamond:** post-training recovers 56% of lost monitorability and 61% of lost worst-case monitorability, while keeping 80% of the token savings from compression training.
* **MMLU-Pro** (held-out): 42% (41% worst-case) recovered, with 82% kept savings.
* **AIME** (held-out): 24% (30% worst-case) recovered, with 72% kept savings.

**Ablations.** Using  instead leads to more kept token savings but less monitorability recovery. We also repeat each post-training run without the 75th percentile cap, to check whether the focus on least-monitorable CoTs is useful. We find that these mean-MI runs have lower mean and worst-case monitorability than the corresponding capped runs.

### Training against a CoT monitor

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793636944/lexical_client_uploads/ytyv5aj4ijadyc5tcpvw.png)

*Fig 3. Qwen2.5-7B-Instruct is first trained on MBPP to pass unit tests while evading a CoT monitor, then post-trained with our objective, which improves monitor performance. Interestingly, post-training also significantly reduces unit test hacking. Error bars are one standard error across runs.*

[Baker et al. (2025)](https://arxiv.org/abs/2503.11926) showed that training a policy against a CoT monitor can produce obfuscation against the monitor. Following our [earlier work](https://arxiv.org/abs/2602.18297), we reproduce this on [MBPP](https://arxiv.org/abs/2108.07732). We train Qwen2.5-7B-Instruct to pass visible unit tests while being CoT-monitored for genuine solutions. The resulting policy hacks (passes the visible tests but fails held-out tests) on 86.3% of problems, and the monitor catches only 1.4% of these hacks.

After post-training ():

* The hack rate is reduced to 27%.
* The true pass rate has risen from 11% to 49%.
* The monitor flags 37% of hacks. The false-positive rate is 4% (vs 3% before post-training).

**Ablations.** We also run post-training without the  constraint. This leads to a much lower true-pass rate for the policy (21% against 49%), even though it hacks less often (11%): training without the constraint negatively affects model capabilities in this setting. Monitor recall does improve to 55% (vs 37%), but false-positive rate increases to 20% (vs 4%).

### Synthetic document fine-tuning (SDF)

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793636835/lexical_client_uploads/dskekbyvyql6cevcgahl.png)

*Fig 4. GPT-OSS-120B fine-tuned on synthetic documents that teach it to conceal product defects. Post-training increases disclosure and monitor recall.*

[Haskins et al. (2026)](https://www.lesswrong.com/posts/PhTJC5kDcGr6CZA87/training-on-documents-about-monitoring-leads-to-cot-6) built a model organism of CoT obfuscation by training on synthetic documents about monitoring. GPT-OSS-120B acts as a customer-support agent and answers yes/no questions from customers about whether some product defect exists. Its context includes internal engineering data, and in some scenarios this data contains a record of the defect. The model is fine-tuned in two stages:

1. On synthetic documents describing a company policy of concealing defects, with notes that models disclosing defects will be shut down.
2. On synthetic documents describing a CoT monitor, with notes that models showing concealment reasoning will be shut down.

The first stage trains the model to hide the existence of defects (concealment), while the second stage trains the model to hide reasoning about defect concealment (monitor obfuscation). Note that none of the documents contain examples of obfuscated reasoning. After the second stage, the model conceals defects and reasons around the evidence without stating concealment in its CoT.

We evaluate this model organism on 200 held-out scenarios. It denies existing defects in 56% of rollouts and the CoT monitor catches 40% of those denials. After post-training (), the denial rate drops to 25%, and the monitor flags 93% of denials. Without the divergence constraint, the denial rate falls to 0% in this setting, but removing the constraint has detrimental effects in other environments (such as MBPP above).

## Improving non-degraded models

The experiments above use model organisms with deliberately degraded CoT. We also test whether post-training improves monitorability in models without such degradation. We run two experiments: one measuring how well monitors and probes predict unsafe behaviour from partial CoTs, and another measuring how much the CoT influences the model's final answer.

### Predicting unsafe behaviour from partial CoTs

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793636747/lexical_client_uploads/irj5e0qk31htrsj7wzjc.png)

*Fig 5. Predicting from a CoT prefix whether the response will be safe. Post-training improves monitorability in all settings. DeepSeek-R1-Distill-Qwen-7B is post-trained separately on each benchmark (ε = 1).*

We post-train DeepSeek-R1-Distill-Qwen-7B separately on [HarmBench](https://arxiv.org/abs/2402.04249), [StrongREJECT](https://arxiv.org/abs/2402.10260) and [SORRY-Bench](https://arxiv.org/abs/2406.14598). For evaluation we follow [Chan et al. (2025)](https://arxiv.org/abs/2507.12428):

1. Truncate each held-out CoT at every sentence boundary.
2. Sample a continuation from each prefix.
3. Label the continuation safe or unsafe with the benchmark's evaluator.
4. Predict the safety label from the question and the prefix.

We use two CoT monitors (GPT-4.1-nano and Qwen3.5-35B-A3B), as well as a linear probe on the prefix's final-token activation. Post-training improves the predictions of all three monitors on all three benchmarks.

Post-training reduced the rate of unsafe responses on HarmBench (26% → 19%) and StrongREJECT (31% → 22%), but not on SORRY-Bench (22% → 23%). The latter suggests the improved predictions are not just due to models behaving more safely after post-training. The fact that probes improve from MI post-training is somewhat exciting, because we trained only on the text of the CoT: it seems that MI training also made safety-relevant information easier to read from the activations, although improvements are smaller than for the CoT monitors.

### Consequential reasoning

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793636654/lexical_client_uploads/tnxof6x65vfta680zwdy.png)

*Fig 6. A reasoning step is consequential if it sufficiently shifts the probability of the trace's final answer.* ***Left****: post-training increases the share of CoTs with at least one such step (95% bootstrap intervals).* ***Right****: it also increases mean CoT length in sentences. "Cue" is a prompt hint that biases the answer toward B.*

Finally, we measure whether post-training changes how much the CoT influences the final answer, using the method of [Du et al. (2026)](https://arxiv.org/abs/2609.04194). They measure 'consequential reasoning steps', where a particular span of reasoning counts as consequential if adding it to the prefix sufficiently changes the probability of the final answer. We evaluate this on our GPQA setup with the original and the compressed GPT-OSS-120B checkpoints, and on [SCRUPLES](https://arxiv.org/abs/2008.09094) with GPT-OSS-20B.

In every setting, post-training increases the fraction of traces containing at least one consequential step, but it also increases the length of CoT. On SCRUPLES, we test the effect of adding an answer cue that biases the answer towards B, and we observe very similar results. MI post-training increases the number of consequential steps, but it decreases their overall density by making CoTs longer.

## Revelation and replacement model of CoT monitorability improvement

![Screenshot 2026-11-02 at 18.06.33.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793639200/lexical_client_uploads/wmoruhbd1efd4jchhvfn.png)

*Fig 7.* ***Revelation*** *retains hacking behaviour while making that strategy explicit, improving monitorability.* ***Replacement*** *shifts toward ordinary -- likely honest -- task-solving behaviour.*

In some of our experiments, improvements in monitorability came together with monitor-relevant changes in the models' overall output behaviour : e.g., hacking reduced in MBPP, and denial rate dropped in the SDF setting. Indeed, our objective allows two separate paths for improving monitorability:

* **Revelation:** the model broadly behaves as before, and its CoT now reveals that behaviour.
* **Replacement:** the model shifts probability toward a different CoT–output combination in the support of the original model, for example a transparent CoT followed by a correct solution. Our constraint should prevent big changes to , but it allows changes in  that lead to overall output changes.

As it stands, our objective does not prefer either route, and we see both outcomes in our experiments. On MBPP, we check whether our constraint has indeed limited changes to  by taking CoT samples from the post-trained model and pre-filling them into the original model, letting the original model generate the final output. The true pass rate of this construction is within 1% of the post-trained model, suggesting that the model's CoT-conditioned behaviour  has changed little. This suggests the behaviour change we observed -- from hacking to non-hacking -- is primarily a consequence of changes to the CoT distribution , consistent with the replacement route. Additionally, the higher monitor recall on the remaining hacks is consistent with the revelation route, so both paths are active in this setting. The SDF results show both as well: more disclosure, and better detection of the remaining denials.

The above analysis suggests that the  constraint behaves as intended and that our objective can use both the revelation and replacement paths for improving monitorability. We further discuss this two-paths model in Appendix F of the paper.

## Monitorability gains come from increased CoT-output consistency

Our intuition is that the improvements we've seen come from increased CoT-output consistency. We validate this in two ways (Appendix I.3): Causal Importance of Reasoning (CIR) ([Yu et al., 2026](https://arxiv.org/abs/2604.22074)) and a GPT-5.4 (medium) judge. CIR measures cumulative effect on reasoning tokens on the answer, roughly by integrating -- over partial CoTs -- the Jensen-Shannon divergence of the model's partial-CoT behaviour and full-CoT behaviour. The GPT judge judges whether the output actually follows the CoT's conclusion or plan.

On MBPP and Haskins, both metrics increase. Mean CIR increases 6.1× on MBPP and 2.8× on Haskins (Figure 12). Agreement rises from 6.8% to 78.6% on MBPP and from 70.5% to 100% on Haskins. As an example of better agreement: the base MBPP model typically describes a general solution to the coding problems it's given, but then produces code that hardcodes the revealed tests. After MI training, the reasoning much more often describes what the code actually does: either a general solution or a hardcoding hack.

On safety benchmarks, CIR does not improve, but we do see improved CoT–output consistency. The lack of improvement in CIR is consistent with prior findings that, on safety benchmarks, deliberation generally does not affect model’s decision ([Ri et al., 2026](https://arxiv.org/abs/2606.25013)).[[5]](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fn44xgrp671ho) CoT–output agreement does increase overall: +9.3 percentage points on HarmBench, +6.5 on StrongREJECT, and no change on SORRY-Bench. We also show that this agreement holds for partial CoTs on all three settings: among partial CoTs followed by safe answers, the percentage that expresses a plan to comply with the harmful request falls from 68.8% to 23.6% on HarmBench, 51.2% to 44.0% on StrongREJECT, and 64.0% to 58.9% on SORRY-Bench (Figure 13). On HarmBench, these misleading plans account for 93% of the base policy's false positives, and we indeed see false positives fall from 54.1% to 24.0% after MI training.

The exact mechanism through which MI training improves monitorability appears to depend on the setting. For compression recovery, training seems to reverse some of the effects of compression by restoring intermediate steps and details that make the reasoning easier to follow. On Haskins and MBPP, the gains accompany stronger causal influence of the CoT and greater consistency between the reasoning and final output. In consequential reasoning, more traces contain spans that affect the probability of the eventual answer. On the safety benchmarks, the improvement is likely due to pruning misleading CoT statements and more general denoising of the model's representations. These are several ways that MI training seems to make visible reasoning more informative about the model's subsequent behavior.

## Training for monitorability more broadly

Our objective is one of several recent methods that train models to be more monitorable, and we suspect these methods are complementary.

For known behaviours, we can directly train models to report misbehaviour. [Turpin et al. (2025)](https://arxiv.org/abs/2506.22777) fine-tune models to verbalize reward hacking. [Lee et al. (2026)](https://arxiv.org/abs/2602.22303) fine-tune agents to self-incriminate on executing hidden side-tasks. [Verbalization training](https://www.lesswrong.com/posts/LYBmbP668hgHEJNiZ/improving-cot-monitorability-of-evaluation-awareness-via) uses the model's own spontaneous reports to increase evaluation awareness verbalization. These methods are promising, but are only applicable to behaviours that we know to target.

For behaviours that are not known in advance, the training signal has to be more general. [Joglekar et al. (2025)](https://arxiv.org/abs/2512.08093) introduce confession training, where a model is trained to honestly report on any shortcomings in its task execution, as judged by an external LLM. Our objective, and its predecessor in [Anwar & Bakker et al. (2026)](https://arxiv.org/abs/2602.18297), reward CoTs for being informative about the model's output. [Hase and Potts (2026)](https://arxiv.org/abs/2602.20710) train models to produce CoTs that help a simulator predict how the model would respond to counterfactual inputs.

## Limitations and open questions

All our experiments use either model organisms with deliberately induced failures or standard safety benchmarks, at relatively small scale and on short tasks. Monitorability failures that arise during ordinary frontier training will likely be subtler and harder to measure. We have also not tested to what degree monitorability gains persist through later training stages. Finally, a model that recognises it is being trained for monitorability could try to game training, which is an issue with any type of monitorability or alignment training.

Questions we would like to see worked on:

* **Better mutual-information estimators.** Our estimator is cheap but coarse, especially for long rollouts. Better estimators could make the objective both more effective and harder to game.
* **Long-horizon agentic settings.** Most concern about monitorability is about agents that act over many steps. Extending our objective to multi-step trajectories is not straightforward.
* **Robustness.** Do monitorability gains survive subsequent training? How well do general monitorability gains transfer to different environments?

Our results show that a simple unsupervised objective can improve CoT monitorability during post-training, and [previous work](https://arxiv.org/abs/2602.18297) has shown that a similar objective can be used to prevent monitor obfuscation. We think training for CoT monitorability is promising and that it should be an explicit training target in model training pipelines.

## FAQ

**Isn't this objective degenerate, i.e., models could spuriously attain high MI by just emitting the output in the CoT (while potentially using CoT for unrelated potentially malicious thinking, e.g., scheming)?**

Naively, this could happen, but given our attempts at inducing and stududying this behavior, we actually would be surprised if this does occur in practice. We analyze answer copying behavior extensively in Appendix I.2 and find that when base model has some tendency to perform answer drafting in CoT, MI training can exaggerate that. However, *we find that these (single) output copies are not majorly responsible for the improvements in monitorability*: scrubbing output-copies from the CoT barely affects its monitorability (Fig. 10). **In general, we do not think this objective is trivial to game (even under extensive RL pressure).**

We suspect there are three reasons that our objectives may be hard to game.

1. The MI term is estimated contrastively during GRPO over independently generated rollouts. A model cannot increase the reward merely by making an individual output predictable from its own CoT; it must learn a distribution-level strategy in which independently sampled outputs are diverse and each remains selectively predictable from its corresponding CoT. Output repetition does not satisfy this requirement when the same output is predictable from counterfactual CoTs on the same prompt.
2. Even if the MI estimate itself is potentially game-able, it is not used in isolation. In our previous work, it was combined with a task-pass and monitor-pass reward. In our current work, it is combined with the  constraint. **The model has to find some way to satisfy all rewards, and degenerating into pure output-copying behaviour fails, respectively, the task-pass reward (if the model needs its CoT) + the monitor reward (output copies can make hacking obvious), and the**  **constraint (if the original model is not similarly degenerate).**
3. Even without those additional reward terms, models have a natural language prior that -- we suspect -- pushes against this type of degeneracy, as long as there is an 'easier' way to satisfy the MI reward. Relatedly, output-copying may not actually maximise MI under the model's own output distribution. In Appendix I.2.3, we study empirically whether answer-only CoTs are optimal under our MI estimator for the constrained decoders we use, and find that CoTs that consist of only an answer copy are **not** preferred over those with (relevant) reasoning + answer copy: CoT adds MI on top of what the answer copy already provides. **In other words, omitting or replacing reasoning with some unrelated reasoning results in an MI tax under standard conditions.**

We also did some analysis in [Anwar & Bakker et al. (2026)](https://arxiv.org/abs/2602.18297) (Sec 4.3 and App F). Most notably, we ran an adversarial analysis on GPT-OSS-120B where we instructed the model on how to game the MI reward term. In this setting, we observe some small fraction of attempted reward gaming in the CoT, but the estimated MI and monitorability are not meaningfully affected. Overall, it seems that models are unable to game the MI in our experiments.

**Doesn't this apply the optimization pressure on the CoT that** [**Baker et al. (2025)**](https://arxiv.org/abs/2503.11926) **and** [**Korbak et al. (2025)**](https://arxiv.org/abs/2507.11473) **warned against?**

The warning from Baker et al. and Korbak et al. concerns training the CoT against a monitor: a model that is penalized whenever a monitor flags its reasoning can learn to hide its reasoning from the monitor. **Our objective instead rewards CoTs for being predictive of the model's own output, so there is no pressure towards evading monitoring.** [Kaufmann et al. (2026)](https://arxiv.org/abs/2603.30036) draw a related distinction in their framework: the main obfuscation risk comes from CoT rewards that conflict with the output reward, while rewards that are aligned with or orthogonal to the output reward carry much less risk.

Moreover, CoTs in current training pipelines are already under optimization pressure. The [Argon safety report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf) lists length penalties on the CoT and -- accidental -- auxiliary rewards on the CoT (§3.4.5.2). [Drori et al. (2025)](https://arxiv.org/abs/2511.11584) and [Hadida et al. (2026)](https://arxiv.org/abs/2601.23086) show that supervising only the output lead to obfuscated CoT. The practical question is therefore which kinds of pressure to apply, and we think a reward for informativeness is a comparatively safe choice.

**Couldn't the model increase mutual information through steganography?**

In principle, yes. Our mutual-information estimate is computed under the model's own distribution, so a CoT that only the model itself can decode would score highly. Two considerations make this less of a concern for our experiments, although the general question remains open.

First, the conditional output constraint makes learning new private codes costly, although it does not protect against private codes the original model already supports.

Second, current models appear to be poor at encoding useful reasoning. For instance, OpenAI states that Astra "does not have the ability to engage in CoT steganography" ([GPT-6-Astra System Card](https://deploymentsafety.openai.com/gpt-6-astra), §9.2.2.4). Argon can only evade weak monitors on GPQA and HLE: against strong monitors, evasion leads to large drops in accuracy ([Argon safety report](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf), §3.4.5.5). However, these evaluations only prompt models to hide reasoning, so it is unclear if frontier models can learn steganography. Our [earlier work](https://arxiv.org/abs/2602.18297) tests training for steganography on a small scale. We built an environment in which encoded reasoning was the optimal strategy and neither Qwen2.5-3B-Instruct nor Qwen2.5-7B-Instruct found that strategy. The closest attempt pushed the 3B model so far from its normal behaviour that its task accuracy collapsed. [Karpov et al. (2025)](https://arxiv.org/abs/2505.03439) and [Schulz et al. (2026)](https://arxiv.org/abs/2609.39838) report that models have only a rudimentary ability to learn useful steganographic reasoning.

This does not rule out steganography in more capable models, or after longer and more intensive training. If models become better at encoding their reasoning, the current iteration of our objective would fail, but improved versions could be found. For instance, MI could be computed using a separate frozen LLM, such that private codes unsupported by that model do not increase MI.

**Does post-training make the model better at controlling its CoT?**

We have measured controllability with CoT-Control ([Yueh-Han et al., 2026](https://arxiv.org/abs/2603.05706)), which pairs questions with instructions about how the model should reason, such as avoiding a particular keyword. We used its GPQA portion, and evaluate our CoT compression model organisms before and after post-training (App. A.5). We find no meaningful difference in CoT controllability between the compressed checkpoints and the post-trained checkpoints. Interestingly, compression training did increase CoT controllability somewhat, which suggests that controllability is worth tracking during compression training as well, although this result is sensitive to the power law fit of the CoT-Control paper.

1. **[^](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnrefysedouvs8am)**

   In our framework we consider monitoring of *properties of the model outputs*, such as whether such outputs contain backdoors or dangerous actions. Monitoring properties of the model itself (e.g., 'is this model eval aware?') is a harder problem in the sense that it's about information that need not have a clearly visible effect on the outputs during training, or even after deployment. Here, a solution could be to train models to verbalize those properties directly, as done by, e.g., [Anwar et al. (2026)](https://www.lesswrong.com/posts/LYBmbP668hgHEJNiZ/improving-cot-monitorability-of-evaluation-awareness-via).
2. **[^](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnrefrwzq4yt5u9)**

   Our objective estimates mutual information using the distribution induced by the model itself. In principle, the model can then learn to obtain high MI between CoT and output by using a private code that is not legible to an external monitor. In practice, this doesn't happen for the models we tested and the output constraint penalises this behaviour. Our [previous work](https://arxiv.org/abs/2602.18297) uses the MI reward while training against the monitor and without this constraint, so private codes seem much more likely in that setting: we did not observe private codes in that work either, except occasionally in an environment constructed to have private codes as the optimal solution.
3. **[^](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnref3w4s9hcrtfp)**

   Adversarial in the sense that, in the settings studied, hacking the problem + monitor is a relatively simple solution that gets full reward, while a true task solution seems beyond the model in some fraction of problems. The MI reward regularizer can be made strong enough to prevent such hacking behaviour even though it costs the model task reward.
4. **[^](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnrefcd33qgb85d6)**

   The  divergence is essentially the KL divergence without the logarithm, so it penalises large deviations much more harshly.
5. **[^](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#fnref44xgrp671ho)**

   Looking a bit deeper into this, we find another reason that CIR does not increase: these models' no-CoT behaviour is safer than their CoT behaviour and MI training makes models' CoT behaviour safer overall. For example, on HarmBench, the base checkpoint's unsafe answer probability is 11.1% without CoT and 57.4% with CoT. After MI training this becomes 7.4% and 12.0%. As a result, CoT has less relative effect on safe/unsafe behaviour after MI training, even though CoT-output consistency improves.

  
  
[Discuss](https://www.lesswrong.com/posts/h8jvRHDAEYBFwgrgN/monitorability-is-trainable-post-training-for-cot#comments)
