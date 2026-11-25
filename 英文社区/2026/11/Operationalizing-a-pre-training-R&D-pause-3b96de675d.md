---
title: "Operationalizing a pre-training R&D pause"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 73
published: "2026-11-26T07:38:35+08:00"
link: "https://www.lesswrong.com/posts/PPzdxdADERWTmHKuG/operationalizing-a-pre-training-r-and-d-pause"
tags: ["预训练暂停", "Jakub Pachocki", "行业标准"]
---

# Operationalizing a pre-training R&D pause

受 OpenAI 首席科学家 Jakub Pachocki 提议启发，作者提出暂停预训练研发4个月、以算力支出为限的行业标准方案。

[阅读原文](https://www.lesswrong.com/posts/PPzdxdADERWTmHKuG/operationalizing-a-pre-training-r-and-d-pause)

## 内容

OpenAI’s Chief Scientist Jakub Pachocki [recently said](https://openai.com/index/perplexity-and-intelligence/):

“I further propose common limits, based on perplexity and other measurements, that developers are committed to not crossing until our ability to understand and monitor AI behavior achieves a certain concrete milestone (such as the development of a successor to CoT monitors). That is, I’d like an industry standard that specifies a first**limit** **on development**, measured by some **key metric** we can track across labs, and **what** concretely**we’d need to achieve** before going beyond it.” [emphasis mine].

Inspired by Jakub’s request, I propose an industry standard for pacing the frontier: **halt pre-training R&D for 4 months.** More specifically:

* **Limit on development**:No stronger pre-trains, or algorithmic and data improvements that could lead to stronger pre-trains in the future if used.
* **Key metric**:Compute spent on pre-training R&D (defined in the appendix), verified by a third-party auditor; to enforce our development limit, we’d limit this compute spend to 0. For added assurance, we should also ensure that no lower perplexity models are trained, and generally we should ensure that there are no large-scale (10^24 FLOP or more) pre-training runs.
* **What we’d need to achieve before going beyond the limit**:Wait 4 months, and then decide whether pre-training R&D is now a good idea.

# Discussion

**Why not just cap perplexity?** Perhaps the most natural pacing proposal inspired by OpenAI’s transparency about perplexity would be: “Don’t train models with lower perplexity for the next 4 months”. While capping perplexity is a good idea, it has some limitations. Halting pre-training R&D addresses two key limitations of just capping perplexity:

1. **Banning lower perplexity models doesn’t ban stronger pre-trains.** The perplexity metric is gameable. There are obvious ways to game it, such as “build a model that doesn’t use the letter Z, and thus has infinite perplexity”. It wouldn’t be so bad if all ways of gaming the perplexity metric were extremely egregious like this. However, it’s plausible that there are ways of building stronger pre-trains without decreasing perplexity where it’s pretty ambiguous whether the methods used count as gaming the “spirit” of an agreement to not decrease perplexity. I think “compute spent on pre-training R&D” is going to be easier to adjudicate (even though it could be hard to adjudicate), and suggest this as the main metric to track for a pre-training R&D halt. However, supplementing this with tracking perplexity will give additional assurance, and is a good idea.
2. **Banning stronger pre-trains doesn’t ban pre-training algorithmic and data improvements, which could potentially be used to quickly create stronger pre-trains in the future.** Just banning stronger pre-trains would be somewhat valuable, because limiting the intelligence of models slows the rate of AI progress (for instance, it dampens an RSI loop). However, it wouldn’t prohibit research on algorithms and data (together, “software”) that enable you to train GPT-6 more compute-efficiently (for instance). This creates a lot of software overhang “dry tinder”. It seems likely that the algorithmic insights used to train GPT-6 more efficiently could be used to sharply increase capabilities in the future. Also, the [abysmal security](https://www.fastcompany.com/91630974/former-doge-staffers-say-they-just-hacked-anthropic-in-less-than-12-hours)of AI companies means that adversaries could easily steal these algorithmic insights and then use them to train powerful models. It’s not obvious that building up “software overhang” is bad. However, especially in light of security concerns, it seems probably best to restrict pre-training R&D in addition to restricting simply making stronger pre-trains. If AI companies disagree with this, they could modify my proposal to only ban making stronger pre-trains instead of banning all pre-training R&D. (This would likely involve auditing large-scale training runs to make sure that new algorithmic ideas are not being implemented into them, and using a comprehensive suite of metrics including perplexity to check that the pre-train isn’t “stronger”.)

**How would perplexity be computed and capped?** I suggest using whatever datasets AI companies currently use internally to measure perplexity for evaluation purposes, and setting the cap at the perplexity that their lowest-perplexity internal models reach right now. Pausing at the current perplexity is valuable because it halts progress immediately.

**Why have the restriction be adjusted after 4 months, instead of after some technical condition like “solving interpretability”?** Choosing one condition of unknown difficulty to achieve and restricting progress until that condition is met seems worse than the more flexible option of restricting progress for a short but meaningful window of time. We don’t know what breakthroughs in alignment or interpretability will occur over these 4 months. If we judge that breakthroughs are adequate to make faster progress safe, we can loosen restrictions. If not, perhaps restrictions should be tightened.

**What should we do during these 4 months?**

* Talk to governments candidly about the danger of powerful AI, and encourage them to take appropriate action. In particular, the government should likely (1) attempt to achieve an [international ban on AI](https://intelligence.org/wp-content/uploads/MIRIs-International-Agreement-Plan-S-1-Pager.pdf) (that would be lifted once we have figured out how to build powerful AI without a large chance of catastrophe), and (2) if an international ban on AI doesn’t work out, adopt plan B (sabotage foreign AI projects to buy as much time as we can for making safety progress domestically).
* Sprint on fixing security issues.
* Work on alignment and AI safety in ways that don’t improve capabilities too much.
* Build up a science of risk assessment. Practice having third parties perform risk assessments.

**What should determine how much we restrict progress after the 4 months?**

* **Security**. Software progress is a threat to national security if adversaries can steal it. Improvements in security might indicate that a faster pace of progress is good.
* **Risk assessments.** Evidence about how aligned and monitorable models are should inform how much we restrict progress after the 4 months.
* **Progress on alignment and interpretability.** If we make breakthroughs in alignment and interpretability, a faster pace of progress might be good. (I’m not very optimistic about this happening in just 4 months, but others are more optimistic.)
* **Geopolitics.** If an international slowdown of AI progress is looking likely, then it might be good to restrict future progress more. Otherwise, the pace of progress might be determined by how far behind US adversaries are, and how aggressive the US is in sabotaging foreign AI projects.

**Why only restrict pre-training progress?** Pre-training improvements aren’t the only way we might get more capable models. Improvements to post-training might also lead to much more capable models. If we just restrict pre-training progress, you might expect that AI companies will shift all the labor and compute they previously spent on pre-training towards post-training, which could be bad.

It might be highly prudent to take more extreme measures than just halting pre-training R&D.

[Limiting the amount of compute spent on AI R&D (of any type, not just pre-training)](https://pacing-ai.com/) is a better way to pace at the moment than just halting pre-training R&D. However, I’m loath to let better get in the way of good. If AI companies are excited about not making pre-training progress, that is laudable and substantially better than nothing.

# Appendix: Definition of pre-training R&D

**Pre-training R&D** is defined as any activities that directly make stronger pre-trains, along with algorithmic and data improvements that could lead to stronger pre-trains in the future. Here are a few of the most central examples of pre-training R&D:

* Pre-training runs. For instance, training with an objective of: next token prediction, masked-token prediction, multi-token prediction.
* Experiments at any scale on architectures, tokenizers, modality encoders, objectives, optimizers, hyperparameters, or scaling laws.
* Research on transferring small-scale results to large scale (e.g., parameterizations and hyper-parameter transfer rules).
* Obtaining, filtering, generating, re-weighting, or ordering pre-training data.
* Inference used to generate synthetic pre-training data.
* Using data attribution methods (e.g., influence functions) to select pre-training data.
* Mid-training, continued pre-training, and context-length extension.
* Producing a base model from existing checkpoints: distillation, upcycling or growing a model, and checkpoint merging.
* Building or running evaluations of pre-training checkpoints to compare training recipes.
* Performance work on the training stack (kernels, parallelism, numerical formats).
* Stability work on the training stack (instability diagnostics and mitigations).
* AI labor spent on any of the above.

Note: R&D which enables more compute-efficient pre-training is banned, because this R&D can often be straightforwardly used to create stronger pre-trains. As a side effect of this, lots of (but not all) R&D which leads to more efficient post-training is also banned, because this R&D could also lead to more efficient pre-training.

**Measuring whether companies are engaging in pre-training R&D.** We can measure how much compute companies spend on pre-training R&D using third-party audits. A third-party auditor should develop a methodology for measuring compute spend on pre-training R&D in conversation with AI companies. This methodology would likely involve receiving a description of the compute workloads performed at the AI company, and using a standardized procedure for identifying pre-training R&D workloads. The third party will likely need to iterate somewhat on its definition as ambiguous cases come up. It’d be helpful to pilot this third-party auditing process as soon as feasible. Whistleblowers could be a backup option for helping verify a halt on pre-training R&D. Overall, this would give us a method for checking whether a company is in compliance with a standard to halt pre-training R&D.

  
  
[Discuss](https://www.lesswrong.com/posts/PPzdxdADERWTmHKuG/operationalizing-a-pre-training-r-and-d-pause#comments)
