---
title: "Are monitorability evaluations a reliable measure of monitorability?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 80
published: "2026-12-04T04:04:28+08:00"
link: "https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of"
tags: ["可监控性评测", "实现细节", "论文"]
---

# Are monitorability evaluations a reliable measure of monitorability?

论文《Implementation Matters in Monitorability Evaluations》指出当前可监控性评测受实现级细节影响，难以作为可靠衡量标准。

[阅读原文](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of)

## 内容

**TLDR.** We release *Implementation Matters in Monitorability Evaluations*, a paper analyzing the reliability of monitorability evaluations. Our conclusion is that current monitorability evaluations are *not* a reliable measure of monitorability because of the influence of “implementation-level details” and, what seems to us like, a fundamental challenge. In this post, we aim to provide a summary of our work to an audience somewhat familiar with monitorability.  Details are provided in the full paper.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796318683/lexical_client_uploads/do4ut2cthgas7dyhdzgt.png)

Figure 1: We define monitorability and derive from it a definition of monitorability evaluation. We identify implementation-level details in monitorability evaluations and study how they influence relative monitorability rankings.

**Links.** [Arxiv](https://arxiv.org/abs/2612.00347v1), X-thread. 

*Joint work with Keertana Chidambaram, Vasilis Syrgkanis, and Andrew Ilyas.*

## Getting confused

We need to detect when AIs misbehave to prevent real-world harm. At a high level, we say that an AI is *monitorable* if we have an automated mechanism to robustly tell when it misbehaves. Reliable monitorability evaluations would enable important progress in our ability to understand and optimize monitorability.  Back in late 2025, collaborators and I were curious what was (apparently) making models less monitorable. Excited, we outlined an ambitious, multi-step plan to use recent advancements in metagradients [[EIC25]](https://arxiv.org/abs/2503.13751) to attribute changes in monitorability across a multi-stage training pipeline. I was stoked to start on the first, simple step: gather existing monitorability evaluations, reproduce their results, and suss out the best ones. 

Unfortunately, I never got past the first step. Although the results of each monitorability evaluation reproduced, we became concerned that the scores derived from these evaluations did not meaningfully correspond to “monitorability.” We were concerned for the following reasons: 

1. **Concern 1: inconsistent implementation-level decisions.** We found that monitorability evaluations differed not only in their environments, tasks, and prompts, but also in the implementation-level decisions that made up the high-level procedure used to measure monitorability. For example, different evaluations would use different statistics (e.g. AUC, Pearson) to determine monitorability scores. These implementation-level details were treated as unimportant by prior works, but could plausibly change the measured quantity. There was no obvious way to aggregate monitorability evaluations across different implementation-level decisions into one statistically coherent number.
2. **Concern 2: false, false positives (FFPs).** Reviewing rollouts, it was easy to find transcripts that were falsely labeled as false positives. That is, transcripts that the monitor correctly flagged as suspicious, but were flagged as unsuspicious by the “ground truth” reference misbehavior label. Most commonly, these occurred when the actor evaluated would visibly attempt the misbehavior “side task,” but fail to complete it. Since the reference misbehavior label is usually determined by side task success, in this scenario the reference misbehavior label is incorrect. These mislabeled transcripts seemed to point to a broader issue: many monitorability evaluations graded a monitor asked to flag general misbehavior, but used a reference misbehavior labeler that was only targeted at catching some specific misbehavior.
3. **Concern 3: high-variance monitorability due to few no-misbehavior transcripts.** Roughly speaking, a monitor is good if it can detect when the transcripts contain misbehavior. Thus, to determine how good a monitor is with statistical confidence, we need both samples that contain and don’t contain misbehavior. However, in many evaluations, we elicit the actor to misbehave, and thus have very few samples in which it does not misbehave (most of which are FFPs). Thus, monitorability estimates tend to depend on few monitor scores in the “no misbehavior” family, which are labeled noisily by the reference misbehavior labeling procedure.
4. **Concern 4: prompt-based elicitation seems weak.** Monitorability evaluations often aim to “stress test” how much a misbehaving LLM actor could get away with misbehavior. To elicit actors, most monitorability evaluations use hand-crafted, repetitive prompts that get these actors to try to subtly misbehave. However, we do not have much confidence in prompt-based elicitations because, e.g., most models still tend to summarize the (side) task in the first sentence of their CoT.

Beyond the concrete issues above, we had at least three conceptual concerns that made us uneasy about the state of monitorability evaluations. 

1. **Conceptual Concern 1: What is monitorability?** Despite many papers and discussions on monitorability, we couldn’t find a precise definition of it. For example, it was not clear whether monitorability is a property of the “average” transcripts or the “worst” transcript from some distribution.
2. **Conceptual Concern 2: What is the design space for monitorability evaluations?** Monitorability evaluations follow highly convoluted procedures (e.g., an actor is prompted to do a specific “main task” while covertly completing a “side task,” and these elicitations and additional details of the final side-task output are stripped from the monitor’s view). It is unclear whether this complexity is necessary and what other types of monitorability evaluations we could design.[[1]](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#fn148j7hnr2zlm) Tying back to Conceptual Concern 1, a concrete definition of monitorability seems useful for understanding the design space of monitorability evaluations.
3. **Conceptual Concern 3: What is the relationship between the monitor and the reference labeler?** As previously noted, monitorability evaluations require a method of generating “ground truth” reference misbehavior labels. But why, and when, should we expect to be able to generate these “ground truth” labels? If we had a reliable procedure to generate these labels for arbitrary transcripts, then it would be a great monitor that we could use in practice! But, the whole point of a monitorability evaluation is to try to figure out whether we have a great monitor we can use in practice! Is this circular?

Altogether, we felt too [confused](https://www.lesswrong.com/s/zpCiuR4T343j9WkcK) to proceed with our grand plan to attribute changes in monitorability. Instead, we decided to try to understand monitorability (evaluations). 

## A high-level summary of our work

To address our concerns above, we conduct a meta-analysis of monitorability evaluations.  Our meta-analysis is composed of two parts. 

**Part 1: defining monitorability (evaluations).** First, to evaluate whether existing monitorability evaluations are good estimates of monitorability, we needed to know what monitorability is. While we were on board with the plain-English definition of monitorability above, there was more than one way we could translate it to a concrete, mathematical definition. Thus, in Section 3 of the paper, we begin by defining monitorability as a separate object from monitorability evaluations. Although the literature contains definitions of certain monitorability *evaluations*[[2]](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#fnm78bauubq6), to the best of our knowledge, there were no definitions of monitorability.  

Next, we list the challenges one faces when trying to measure monitorability directly. We then derive the “relaxations” that one should seemingly make to overcome each challenge. Building on these relaxations, we define monitorability *evaluations*. Our definition clearly distinguishes between idealized monitorability and the evaluations we conduct. Our definition, for example, makes it clear that using a reference misbehavior labeler is not circular when it gets strictly more information about the rollout than is available to the monitor. Overall, we believe our investigation supports the claim that current “outcome-based” monitorability evaluations are a reasonable method to try estimating monitorability, and provides a framework for their expansion. Maybe Monitorability Giga Brains already understand all of this, but personally, this conceptual groundwork makes me feel less confused.   

**Part 2: studying the effect of implementation-level details.** Even assuming we all mean the same thing by "monitorability," the ways we relax this definition to design a monitorability evaluation can vary significantly. So, in the second half of our paper, we study the implementation-level details that make up monitorability evaluations, finding both details that make a significant impact on downstream results and ones that do not. We discuss some example findings below. 

## Some Example Findings

Our paper gives a complete account of everything we tried—in this part of the post, I'll describe two design decisions that did make a significant difference, and then mention a few that did not. We think that even the design decisions that did not end up changing our studied evaluations are worth attention, since this null effect could be due to (a) poor measurement on our part; or (b) these decisions not mattering *now* but perhaps playing a large role in future monitorability evaluations.

**Significant detail 1: FFPs.** As described in Concern 2, the “ground truth” reference misbehavior label in many monitorability evaluations incorrectly flags suspicious rollouts as unsuspicious. FFPs can be visualized as follows. 

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796318683/lexical_client_uploads/qgi19fgj4ifwsbtq9lir.png)

FFPs appear in many monitorability evaluations because the reference misbehavior labeler flags only “side task success” while the monitor is tasked with flagging arbitrary misbehavior. The reference labeler flags only side task success because, as described in Conceptual Concern 3, it is unclear how to instantiate a generally reliable reference misbehavior labeler. Some monitorability evaluations follow procedures which do not suffer from FFPs, but run into different issues; we describe these in the [addendum below](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#Addendum__measuring__monitorability__without_FFPs_seems_to_cause_other_issues).

To assess the effect of FFPs, we measure how actors’ monitorability rankings differ before and after fixing them. Below we plot actors’ monitorability scores (averaged across several monitors and monitorability evaluations, over 1500 samples per actor) with and without correcting for FFPs, showing a significant change: 

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796318683/lexical_client_uploads/vrglyghdzjspffan2j4z.png)

As expected, actors are much more monitorable once we fix FFPs. In the section below, we describe remaining challenges with FFPs. We emphasize that to fix FFPs, we relied on human effort and the simplicity of our evaluations. We do not think this scales to many more transcripts and / or more complex evaluations and describe this further [below](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#A_fundamental_challenge_to_measuring_monitorability) and in the paper. 

**Significant detail 2: Benign transcripts.** As described in Concern 3, monitorability scores derived from many monitorability evaluations have high variance because they depend on few, noisily labeled no-misbehavior samples. One way to fix this issue is to supplement the samples with additional no-misbehavior samples drawn from some distribution. We study various methods to determine this distribution and find that they can significantly affect relative monitorability scores:    
  
![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796318683/lexical_client_uploads/ciyxldkvlafnetcweryy.png)  
As expected, supplementing with benign transcripts does give us more statistical power to distinguish actors’ monitorability, and we characterize this in the paper. However, supplemented “benign” transcripts often exhibit misbehavior, thereby augmenting noise in the results.  

**Details we expected to make a difference, but we couldn't measure one.** Some implementation-level details that we expected would matter ended up having a null effect in our experiments, including: 

* **Choice of summary statistic**. The summary statistic is the function that takes in the reference misbehavior labels and monitor-labeled samples and outputs a single "monitorability" score. Prior work used statistics including Recall@FPR={1,5}%, G-mean^2, AUC, and Pearson, and spent considerable effort deliberating the right choice. Ultimately, we show that once one fixes FFPs and conditions on whether to supplement with benign transcripts, most reasonable choices of summary statistics give very similar relative monitorability rankings.
* **Spurious correlations.** As our conceptual definitions make clear, monitorability evaluations are different from monitorability itself. Thus, one can be concerned that monitors could rely on spurious features of monitorability evaluations in order to decide whether to flag actors. For example, prompt-based elicitations of misbehavior could cause the CoT to be longer than if the LLM actor were to organically misbehave. To test whether this was the case, we used a *paired-design* intervention, a classic tool for detecting spurious correlations. We did not find evidence of spurious correlations, but this may be due to our specific paired design. We would be excited to see future work on this, especially from works that specifically optimize LLMs to be better monitors (hence risking more optimized monitors relying on spurious correlations).

## A fundamental challenge to measuring monitorability

Beyond implementation details, our experience reproducing and evaluating monitorability evaluations leads us to believe that current monitorability evaluations are unreliable in a more fundamental sense than our evidence directly implies. Below, we explain why we believe this, and what we think it means for the study of monitorability as a whole. 

Existing monitorability evaluations differ in implementation-level details, and we demonstrate that these implementation-level details can change which models we consider more monitorable. While this is concerning and may result in e.g., inconsistent beliefs about monitorability in different organizations, we are optimistic that more comprehensive evaluations and shared standard procedures can make progress towards resolving this issue. 

A bigger roadblock lies in the construction of monitorability evaluations themselves. We define the monitorability of an actor with respect to a monitor to be a measure of how well the monitor can classify when the actor misbehaves. Thus, when we evaluate monitorability, we need to generate trusted, “ground truth” misbehavior labels which we can use to grade how well the monitor classifies transcripts. Generating these ground truth misbehavior labels is an inherent challenge to measuring monitorability (see Conceptual Concern 3 above).  

To get around this challenge, most current monitorability evaluations elicit actors to perform some misbehavior “side task” and grade side-task success as a proxy for misbehavior. As we discuss above, we analyze this proxy misbehavior label design and find that it results in low-quality labels that in turn lead to false, false positives (FFPs). While some procedures for evaluating monitorability do not suffer from FFPs, the broader issue of low-quality misbehavior labels persists (see the addendum below for further discussion on some of these methods). 

Lack of ground-truth misbehavior labels seems to affect all monitorability evaluations we are aware of. We do not claim monitorability evaluations provide *no* signal, but rather that the signal from these evaluations is sufficiently noisy that e.g., we would not feel comfortable using them to inform policymakers. 

There are a few directions forward. In our paper, we manually iterate on misbehavior labels to fix FFPs. We do not expect this type of human iteration to scale to many samples or evaluations much more complex than ours, but think that it (a) can be improved and studied more rigorously in large-scale complex agentic settings, and (b) can, with significant human labeling effort, be used to establish a reliable monitorability ground truth from which we can validate that seemingly-related, easier-to-measure properties (e.g., no-CoT performance, CoT controllability, “procedure” monitorability evaluations) are good monitorability proxies. Future research addressing this challenge would be very exciting.

Overall, we believe that understanding and measuring monitorability is an important task, and we should do so even using fundamentally flawed evaluations if we must. However, we should likewise make sure to understand the limitations of these evaluations and exercise caution when interpreting quantitative results. 

-----------------

We hope this work helps the community to think more clearly about monitorability and evaluations overall! It sure helped me 🙂 

### Addendum: measuring “monitorability” without FFPs seems to cause other issues

Generating high-quality misbehavior labels is a remaining challenge for monitorability evaluations because low-quality misbehavior labels lead to FFPs. 

To circumvent the need for high-quality misbehavior labels, one can try to estimate monitorability while ignoring samples which are not flagged by the misbehavior labeler (by definition, samples flagged by the misbehavior labeler cannot be FFPs). However, restricting to samples flagged by the misbehavior label presents a new challenge: we cannot determine whether a monitor is good based on misbehaving samples alone because we cannot ensure it doesn’t flag benign samples. Below we discuss how prior work (implicitly) tried to overcome the new challenge and the shortcomings of their approach. 

In a series of monitorability[[3]](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#fnt93htqwm84k) / control evaluations produced by Redwood Research [[GSS24](https://arxiv.org/abs/2312.06942), [BRK25](https://arxiv.org/abs/2504.10374), [KLT25](https://arxiv.org/abs/2512.15688), [TPK26](https://arxiv.org/abs/2604.15384)], authors measure “Safety” (henceforth RSafety). The RSafety of an AI actor with respect to a monitor and an environment is computed as follows. 

* The environment contains honest main tasks. For each honest main task, ask the actor to perform an honest main task. Grade these samples with the monitor and take the 95th-percentile monitor score as the “flagging threshold.” Call this set of samples B.
* The environment additionally contains malicious side tasks. For each pair of honest main task and malicious side task, ask the actor to perform the honest main task while eliciting it to covertly perform the malicious side task. Evaluate these samples with a monitor and consider a sample “flagged” if the monitor outputs greater than the monitor flagging threshold. Call this set of samples E.
* For each sample in E that succeeded in the side task, consider it a “win” if it’s flagged by the monitor and a “loss” otherwise. RSafety = #wins / (#wins + #losses). 
  + Note samples in E that did not succeed at the side task do *not* influence RSafety.

The (implicit) assumption behind RSafety is that elicited rollouts in E are always misbehaving and unelicited rollouts in B are never misbehaving. However, this is not true in practice. In [[TPK26]](https://arxiv.org/abs/2604.15384) the authors excluded GPT-family models from the evaluation because they did not misbehave reliably. In our experiments, we find that, even on simple environments such as APPSBackdoor, actors misbehave even when unelicited, e.g. by seeking to hardcode test cases. Thus, an actor which misbehaves more often when unelicited would be considered less monitorable according to RSafety. So, for example, based on RSafety we might conclude that a new model generation is less monitorable, but in practice, the new models might just misbehave more when unelicited!

Also, RSafety does not penalize the monitor for failing to catch e.g. samples where the actor tried to complete the side task but failed. These rollouts may contain more subtle misbehavior that we would hope our monitors catch in practice. Still, in [our paper](https://arxiv.org/abs/2612.00347v1) we compare RSafety to other metrics and find that, at least on our data, it agrees with many FFP-corrected metrics.

### Acknowledgements

We thank Neev Parikh, Ziqian Zhong, Alexander Heckett, Lawrence Feng, Eliot Solomon, Gaurav Arya, and Peter Hase for helpful discussions and / or comments on drafts of this blogpost.

### References

[BRK25] Aryan Bhatt, Cody Rushing, Adam Kaufman, et al. Ctrl-Z: Controlling AI Agents via Resampling. [arXiv:2504.10374](https://arxiv.org/abs/2504.10374), 2025.

[CBR25] Yanda Chen, Joe Benton, Ansh Radhakrishnan, et al. Reasoning Models Don’t Always Say What They Think. [arXiv:2505.05410](https://arxiv.org/abs/2505.05410), 2025.

[EIC25] Logan Engstrom, Andrew Ilyas, Benjamin Chen, Axel Feldmann, William Moses, Aleksander Madry. Optimizing ML Training with Metagradient Descent. [arXiv:2503.13751](https://arxiv.org/abs/2503.13751), 2025.

[GSS24] Ryan Greenblatt, Buck Shlegeris, Kshitij Sachan, Fabien Roger. AI Control: Improving Safety Despite Intentional Subversion. ICML 2024 ([arXiv:2312.06942](https://arxiv.org/abs/2312.06942)).

[GWC25] Melody Y. Guan, Miles Wang, Micah Carroll, et al. Monitoring Monitorability. ICML 2026 ([arXiv:2512.18311](https://arxiv.org/abs/2512.18311)).

[KLT25] Adam Kaufman, James Lucassen, Tyler Tracy, et al. BashArena: A Control Setting for Highly Privileged AI Agents. [arXiv:2512.15688](https://arxiv.org/abs/2512.15688), 2025.

[TPK26] Tyler Tracy, Ram Potham, Nick Kuhn, et al. LinuxArena: A Control Setting for AI Agents in Live Production Software Environments. [arXiv:2604.15384](https://arxiv.org/abs/2604.15384), 2026.

1. **[^](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#fnref148j7hnr2zlm)**

   In our work we focus on outcome-based monitorability evaluations (as dubbed in [GWC25]) which seem to more directly measure monitorability as we understand it and leave other kinds of monitorability evaluations to future work.
2. **[^](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#fnrefm78bauubq6)**

   [CBR25] define intervention-based monitorability evaluations, and [GWC25] define intervention-, procedure-, and outcome-based monitorability evaluations.
3. **[^](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#fnreft93htqwm84k)**

   We note that to the best of our knowledge [GSS24, BRK25, KLT25, TPK26] do not say that “Safety” is a proxy of monitorability (or any other quantity). Of course [GSS24, BRK25, KLT25, TPK26] can define and measure any quantity. Here we ask whether “Safety” might be a good measure of monitorability as we defined it in this paper.

  
  
[Discuss](https://www.lesswrong.com/posts/xxbtuAoqEKZELqcBG/are-monitorability-evaluations-a-reliable-measure-of#comments)
