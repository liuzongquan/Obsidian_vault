---
title: "Toward a science of RL dynamics"
source: "AI Alignment Forum"
category: "英文社区"
score: 74
published: "2026-12-04T00:46:24+08:00"
link: "https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics"
tags: ["RL动力学", "AI安全", "研究议程"]
---

# Toward a science of RL dynamics

Apollo Research 撰文主张将 RL 动力学作为 AI 安全研究支柱，提出量化预测方向。

[阅读原文](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics)

## 内容

**TL;DR**. In this blog post, we argue for a science of RL dynamics as a crucial pillar in AI safety[[1]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnc1dj9rfeiip) to enable principled mitigations that remain robust for future RL training.[[2]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fn4n1e49dbh6)

*This is the first post in a series of two. In* [*our second post*](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8) *(*[*arXiv*](https://arxiv.org/abs/2612.04323)*), we describe a specific direction we pursued.*

---

Which training pressures cause misaligned traits to change during RL? Are proposed mitigation techniques sufficient to eliminate *all* of these pressures, and will they remain successful post-[RSI](https://en.wikipedia.org/wiki/Recursive_self-improvement)? Answering these questions requires understanding *RL dynamics*, that is, how traits (which include behaviors and cognitive patterns) of AI systems change during RL runs.

So far, RL dynamics has been predominantly studied empirically ([Apollo Research, 2026](https://www.apolloresearch.ai/science/measuring-reward-seeking-via-contrastive-belief-updates); [Anthropic, 2025](https://www.anthropic.com/research/emergent-misalignment-reward-hacking); [Schoen & Nitishinskaya, 2026](https://alignment.openai.com/metagaming); [Pan et al., 2022](https://arxiv.org/html/2201.03544)). Here, we argue for a science of RL dynamics that identifies the principles explaining why traits change during RL and makes quantitative predictions (see also [Biderman et al. (2026)](https://arxiv.org/abs/2606.06533) and [Young et al. (2026)](https://arxiv.org/abs/2612.02221)).

Studying the training dynamics is essential since neither final training performance nor rewards in individual environments tell us which strategy the final model pursues and why training selected one strategy over another.[[3]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnkgurnucoqih) For example, reward-seeking (reasoning about and optimizing for reward) can lead to more reward early in training, even though the model could reach maximal reward without it. Additionally, in [our second post](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8), we find that a reward advantage is neither sufficient nor necessary for a trait to increase; instead we should look at *how* the model learns.

RL dynamics spans a wide range of behaviors and cognitive patterns. At Apollo Research, we focus on scheming-related traits.[[4]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnpf3igm7z71l) With this focus, we identify three central goals for the field of RL dynamics, ordered from short- to long-term:

1. Develop tools to analyze training pressures in frontier RL runs
2. Gather evidence on training pressures toward scheming-related traits
3. Predict the final model’s traits before the run begins

We now discuss these in turn. After that, we discuss why an ambitious understanding of RL dynamics is possible at all.

![Two schematic panels show how different training pressures can raise or lower reward-seeking, and how changing the mix of training environments could affect its rise over time.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796138435/lexical_client_uploads/fomdavzjc09fsb7rlxwm.png)

**The aim of RL dynamics: explain observed changes in traits and predict the effects of changing training environments**. **a:** schematic of possible contributions to an observed net increase in reward-seeking, with some effects increasing reward-seeking and others decreasing it. **b:** schematic of a possible prediction based on a: having fewer hackable environments is conjectured to weaken the increase in reward-seeking, while higher environment diversity is conjectured to strengthen it. We do not expect simply reducing these pressures and strengthening opposing pressures to suffice to eliminate reward-seeking.

## 1. Develop tools to analyze training pressures in frontier RL runs

*Which training pressures toward misaligned traits did an RL run contain?*

Apollo Research intends to conduct training run assessments as embedded evaluators ([Apollo Research, 2026](https://www.apolloresearch.ai/science/we-need-3rd-party-training-run-evaluations); [Apollo Research, 2026](https://www.apolloresearch.ai/blog/embedded-evaluators-are-necessary-for-meaningful-external-testing)). Such evaluations need tools to verify claims like “training did not directly incentivize subversive actions” ([Apollo Research, 2026](https://www.apolloresearch.ai/blog/towards-embedded-evaluations-for-scheming-propensities#claim-11-training-did-not-directly-incentivize-subversive-actions)). Current tools detect which traits occur in rollouts.[[5]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnueqhh738ob) They cannot yet confidently tell us whether training reinforces these traits.

Beyond training run assessments, these tools are central to building a science of RL dynamics. They connect an observation, such as an increase in reward-seeking, with its potential causes, which can then be tested in controlled experiments.

What could these tools look like? A natural baseline is to measure the reinforcement gap of a trait in each environment ([Young et al., 2026](https://arxiv.org/abs/2612.02221)), for example whether scheming receives higher reinforcement than not scheming. However, in [our second post](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8), we find that a positive gap is neither necessary nor sufficient for a trait to become more frequent. We therefore also need measures of how training on one trait or environment affects others.[[6]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnh40ggky8d4h)

## 2. Gather evidence on training pressures toward scheming-related traits

*Which training pressures toward scheming-related traits does RL training typically produce, and will these pressures persist on the current trajectory?*

Understanding every training pressure and its mitigating factors is likely infeasible ([Africa & Irving, 2026](https://resolution.org/post/thousand-dimensional-structure/)). In line with our [science of scheming agenda](https://www.apolloresearch.ai/science/science-of-scheming), we therefore restrict ourselves to pressures that (1) we expect to meaningfully affect the traits of future AI systems and (2) are unlikely to be mitigated on the current trajectory.

A candidate for such a pressure is the diversity of RL training environments. The more diverse the environments, the more useful a strategy that applies across them, such as reward-seeking, becomes compared with local heuristics ([Mallen & Shlegeris, 2025](https://www.alignmentforum.org/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1)).[[7]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnety05jnh4ec) Based on [Meinke (2026)](https://www.lesswrong.com/posts/9FH49ZgJFW4WtbxLi/physics-of-rl-toy-scaling-laws-for-the-emergence-of-reward), we therefore predict that increasing diversity at fixed compute strengthens the pressure toward reward-seeking[[8]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnoqjp00z5soh) (note that reward-seeking is required for some paths toward scheming[[9]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnqxs6zc7zd5n)). We find supporting evidence for this prediction in a controlled toy setting in [our second post](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8). If the prediction holds, reward-seeking can still emerge even after simpler causes, such as hackable environments, are patched.[[10]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnd2tfwqxik6g) More broadly, we aim to identify scaling trends and laws such as how scheming-related traits change as quantities such as training diversity increase.

Gathering evidence on scheming-related training pressures also indicates *where* in the training pipeline a pressure comes from. Commonly, a change in traits during RL is attributed to pressures from RL environments and/or from personas ([Hubinger, 2025](https://www.alignmentforum.org/posts/epjuxGnSPof3GnMSL/alignment-remains-a-hard-unsolved-problem); [Pachocki, 2026](https://openai.com/index/an-alien-mind/)), or more generally from what the model brings from pre-training, such as its knowledge, initial skills and coupling of traits. For example, reward-seeking could rise because it is directly useful for obtaining reward, which locates the pressure in RL training, or because RL favors capable and persistent personas that also seek reward, which depends on trait couplings in the model that enters RL.

## 3. Predict the final model’s traits before the run begins

*Which scheming-related traits will a model have after an RL run that has not yet started?*

Currently, frontier AI systems are trained while being monitored for failures, which may then be patched before training is rolled back or continues ([OpenAI, 2026](https://openai.com/index/pacing-model-development-cyber-capabilities/); [Anthropic, 2026](https://www.anthropic.com/news/improving-alignment-security-efforts)). This approach relies on failures being observable, and on the existence of effective interventions that address the root cause of the problem. More capable AI systems are probably less likely to show signs of misalignment if they better know when misalignment will be caught and if they can conceal it better in the first place. Moreover, training failures are more likely to be catastrophic. We therefore need to predict a model’s traits before a large training run begins.

Whether a trait becomes more frequent depends on the balance of pressures that favor and oppose it, so such predictions must be quantitative. To this end, we first need to identify the quantities that determine the outcome of RL, such as the model’s initial propensity for a trait, the reinforcement gap for that trait, and the transfer between environments. We then need to understand the training pressures acting on these quantities, that is, to write down explicit equations for how they change during training. The predictions we can make depend on the extent to which these equations can be solved.

We envision three levels of prediction. (i) Scaling laws and qualitative trends from tractable limits, such as the diversity prediction of the second goal, which can be extrapolated from smaller models or shorter runs. (ii) Bounds that follow from the structure of the equations even where they cannot be solved, in the spirit of the second law of thermodynamics, for example a bound on the growth of hidden reasoning in terms of measurable quantities. (iii) A full stochastic model of an RL run that tracks a few macroscopic quantities—such as the propensity for a cognitive pattern and its reinforcement advantage, in place of individual parameters—and predicts their evolution from the pre-RL model and the training environments.

## Why it is possible to achieve our goals

*This section is important, but contains more speculative high-level thoughts.*

RL training of frontier models is highly complex, which raises the question of whether its outcome can be predicted without running the entire training process. A key requirement to build any science is that its claims are empirically testable. For RL dynamics this has become possible, since many traits we care about, such as reward-seeking, already occur in current models and can be measured, if imperfectly, through chain-of-thought, probes and action analysis. In addition, pre-training followed by RL has emerged as a plausible route to superintelligence since the release of o1 and o3 ([OpenAI, 2024](https://openai.com/index/learning-to-reason-with-llms/); [OpenAI, 2025](https://openai.com/index/introducing-o3-and-o4-mini/)), which restricts the class of training processes to be understood. We therefore have a window of opportunity to run experiments, test predictions and iterate on current models.

Moreover, simple underlying principles may be sufficient to describe RL dynamics across typical training setups. Two considerations support this expectation. First, reward-seeking occurs across AGI companies, including OpenAI, Anthropic, Google DeepMind, DeepSeek, and Moonshot AI ([OpenAI, 2026](https://deploymentsafety.openai.com/gpt-6-astra/metagaming-in-training); [Anthropic, 2026](https://www.anthropic.com/claude-sonnet-5-5-system-card#page=86); [Google DeepMind, 2026](https://storage.googleapis.com/deepmind-media/gemini/gemini_3-7_flash_fsf_report.pdf#page=39); [Handshake, 2026](https://joinhandshake.com/research/ai/deepswe-reward-hacking/#h_c84d77dd90bc)), so its emergence is unlikely to depend on details specific to one company, such as RL algorithms, optimizers or RL environments.[[11]](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnqm8vr7y0uth) Second, the scale of training may itself help to establish such principles. Large systems often admit effective descriptions that do not refer to their individual constituents, an idea captured by “more is different” ([Anderson, 1972](https://www.columbia.edu/itc/sociology/watts/w3233/client_edit/anderson_more.pdf)). Just as chemistry describes reactions without a quantum-mechanical treatment of every molecule, we expect an effective description at the level of model traits rather than of individual parameters.

Building such a science takes time and effort. However, we expect AI labor to speed it up, since current systems appear capable of automating some aspects of theoretical work and most aspects of running and analyzing experiments.

## Conclusion

Our goal is to establish a science of RL dynamics that identifies the principles underlying how traits change during RL. Such a science is needed to tell whether mitigations address all training pressures toward misaligned traits, and whether they remain successful as RL training scales up. We believe that understanding these dynamics is necessary to reduce AI risk to low levels.

We have worked on a specific direction already, which we describe in [our second post](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8). The post contains inspiration and concrete ideas for making progress on RL dynamics. We invite researchers from a wide range of backgrounds to contribute, both by developing this approach and by exploring others.

---

*For their feedback, we thank (in alphabetical order): Edward James Young, Gabriel Wu, Jason Wolfe, Jenny Nitishinskaya, and Marius Hobbhahn.*

1. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefc1dj9rfeiip)**

   The phrase ‘a crucial pillar in AI safety’ is adapted from [Hubinger et al. (2023)](https://www.alignmentforum.org/posts/ChDH335ckdvpxXaXX/model-organisms-of-misalignment-the-case-for-a-new-pillar-of-1).
2. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnref4n1e49dbh6)**

   Once we have a robust understanding of RL dynamics, we can shift to developing principled mitigations. You can see developing mitigations as a fourth goal that is pretty far into the future.
3. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefkgurnucoqih)**

   Moreover, studying the training dynamics instead of the final checkpoint of the model is crucial to successfully distinguish a schemer from an aligned model: both can behave identically on every test we can run, even though they would act differently in other situations such as deployment. To understand which strategy the model is likely to learn, we need to study the pressures it encounters during training.
4. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefpf3igm7z71l)**

   Other traits are important too, and we encourage work on understanding how RL shapes them.
5. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefueqhh738ob)**

   For example, we can measure behaviors using static checkers or LLM graders. Cognitive patterns are typically harder to measure; chain-of-thought analysis and probes of internal activations are starting points.
6. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefh40ggky8d4h)**

   Our [second post](https://www.alignmentforum.org/posts/E9autEXtf8kfaGhg8) compares predicted and observed changes in the rate at which a trait is expressed, quantifying what the analysis accounts for and what discrepancy remains.
7. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefety05jnh4ec)**

   Diversity is a proxy: we care about how useful reward-seeking is compared with environment-specific heuristics, and more diverse environments increase that usefulness.
8. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefoqjp00z5soh)**

   For a related argument, see [Hebbar (2025)](https://www.alignmentforum.org/posts/ntDA4Q7BaYhWPgzuq/reward-seekers).
9. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefqxs6zc7zd5n)**

   In the classic taxonomy of scheming ([Carlsmith, 2023)](https://arxiv.org/html/2311.08379v3), reward-seeking amounts to playing the training game, which is a prerequisite for coming out of training as a schemer. On the other hand, it is plausible that AIs will scheme at inference time, for which models need not seek reward during training ([Mallen, 2025)](https://blog.redwoodresearch.org/p/training-time-schemers-vs-behavioral).
10. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefd2tfwqxik6g)**

    Reward-seeking could also be inherited from training on earlier models’ outputs. Observing it in a later model does not by itself establish that it solely arose during that model’s RL run.
11. **[^](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#fnrefqm8vr7y0uth)**

    There might be shared information about RL algorithms across AGI companies, and they might buy environments from the same suppliers. However, to the extent that their training pipelines are the same, there is only one setup to understand, which also simplifies the study of RL dynamics.

  
  
[Discuss](https://www.alignmentforum.org/posts/TEZthBYD3Qimmb6SK/toward-a-science-of-rl-dynamics#comments)
