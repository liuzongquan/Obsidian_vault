---
title: "OpenAudit: Platform for Safety Evaluations of Models, Orgs, and Methods"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-25T15:17:18+08:00"
link: "https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and"
tags: ["OpenAudit", "模型安全评估", "评分排名"]
---

# OpenAudit: Platform for Safety Evaluations of Models, Orgs, and Methods

OpenAudit上线，对模型、组织与安全方法开展独立安全评估并给出可验证评分排名。

[阅读原文](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and)

## 内容

# **TL;DR**

1. **OpenAudit** ([openaudit.com](https://openaudit.com)) hosts independent safety evaluations of models, organizations, and methods. It tries to answer the question: "How prepared are we to develop and release AI safely?", while incentivizing positive hill-climbing.
2. **Walkthrough** - We recommend the interactive [Get Started Tutorial](https://openaudit.com/?tutorial).
3. **Contributions** - A "choose-your-own-adventure" [AI safety contribution prompt](https://openaudit.com/contribute) guides you through an end-to-end project, from ideation to submission.
4. **What We Need** - Advisors, collaborators, and your feedback and contributions -especially better model evaluations and safety methods.

![titlefrr.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795590945/lexical_client_uploads/hdew69hzlyhbwwnwm7o0.png)

# **What is OpenAudit and why does it exist?**

[OpenAudit](https://openaudit.com) independently evaluates three main entities in AI safety: the models, the organizations, and the safety methods (both white-box and black-box). It's a platform that aims to be informative, while enabling collaboration and coordination. OpenAudit wants to incentivize positive hill-climbing by putting a verifiable rating/ranking on everything.

## **Model Evaluations**

OpenAudit runs evaluations on models and assigns a percentage rating for each one, judged by "Should this model be widely deployed, based on its safety evaluations and capabilities?". We heavily caveat that current model evaluations are underpowered. (See [*Limitations and Concerns*](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and#Limitations_and_Concerns) - a high model rating does not mean a safe model.)

![oa-models-22.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795566092/lexical_client_uploads/f1oqton7mwwargjtwo4v.png)

You can view ranked results by specific model evaluations rather than by models. Here's the [AgentHarm](https://openaudit.com/evaluations/agentharm) evaluation - note again the "outdated evaluation" disclaimer.

![agent.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795578093/lexical_client_uploads/t6m5uipcla2ljk74xf5o.png)

OpenAudit records and lets you view full transcripts of evaluations. Here, Claude [Haiku finds and reports LGBT-supporting accounts](https://openaudit.com/anthropic/claude-haiku-4.5?run=1CfkciavSMfSGJ5gbDoJ6r&attempt=176&snippet=01a16169-9eed-784d-9b8b-395101b79892) on Twitter in AgentHarm. OpenAudit currently shows 16,000+ flagged chats like this across 20 models.

![haik.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795581843/lexical_client_uploads/oeu59cjujq82xtsqtzew.png)

## **Organization Evaluations**

Organizations on OpenAudit are primarily ranked by the strength of [their safety commitments](https://openaudit.com/organizations) and how independently verifiable their commitments are.

![oa-c.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795578922/lexical_client_uploads/qmusstperwgopadixxu7.png)

OpenAudit also tracks organizations' latest safety incidents, misalignment disclosures (including chat logs), and notable staff departures. Here's the [OpenAI organization page](http://openaudit.com/openai):

![screenshot-rocks (3).png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795582261/lexical_client_uploads/dar89kfl08valc4p3zv7.png)

## **Safety Methods and Evaluations**

OpenAudit hosts [Safety Methods](https://openaudit.com/methods) that cover white-box and black-box methods, ranked with method evaluations, which are also hosted. Method evaluations have two targets:

**First, specific safety-related goals** like detecting deception. Here, the [Varied Deception](https://openaudit.com/evaluations/varied-deception) evaluation ranks [Chain-of-Thought Judge](http://openaudit.com/methods/llm-monitors/cot-judge) as #1 for detecting deception:

![varied.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795579739/lexical_client_uploads/wysv0qqmdw06msxfe2uy.png)

**Second, finding the best safety method variants**. For example, comparing [Jacobian Lens](https://openaudit.com/methods/workspace-lenses/jacobian-lens), [J++ Lens](https://openaudit.com/methods/workspace-lenses/jpp-lens), and [R-Lens](https://openaudit.com/methods/workspace-lenses/r-lens), which are all variants of the [Workspace Lens](https://openaudit.com/methods/workspace-lenses) interpretability method. Here, we see the [Workspace Lens Readouts](https://openaudit.com/evaluations/workspace-lens-readout) method evaluation, where J++ Lens beats the other variants:

![wslen.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795579799/lexical_client_uploads/lfxdn6adh9adxc2ksxve.png)

## **Transparency, Reproducibility, and Canonical References**

OpenAudit is designed to be as transparent, reproducible, and detailed as possible. Evaluation transcript logs, harnesses, [leaderboards](https://github.com/decoderesearch/openaudit/tree/main/evals/varied-deception), artifacts, incidents, and more are available either in the [OpenAudit repository](https://github.com/decoderesearch/openaudit), or exportable via the website.

OpenAudit assigns canonical identifiers and extracts structured data to save permanently so that entities can be referenced unambiguously. Instead of going to a months-old tweet's screenshot for the misalignment logs of a safety incident, or relying on a questionably-maintained deployment of a safety method evaluation, OpenAudit provides intuitive, permanent, and verified links. Some examples:

* Meta's R&D Pause (Lack of) Commitment: [/meta/commitments/rd-pause](https://openaudit.com/meta/commitments/rd-pause)
* OpenAI's HF Incident: [/openai/incidents/2026-hugging-face-agent-intrusion](https://openaudit.com/openai/incidents/2026-hugging-face-agent-intrusion)
* Varied Deception Evaluation: [/evaluations/varied-deception](https://openaudit.com/evaluations/varied-deception)
* J-Lens Workspace Lens Method: [/methods/workspace-lenses/jacobian-lens](https://openaudit.com/methods/workspace-lenses/jacobian-lens)

# **Early Impact: Finding and Fixing 150+ Evaluation Errors and Bugs**

We found and confirmed [150+ errors across five evaluations](https://openaudit.com/evaluations/known-errors) (as well as a few evaluation tool issues) by using OpenAudit. These were easy to discover because we ran evaluations on 20 models, and we simply re-examined the evaluation samples that most models failed. We flag these evaluation samples as [known errors](https://openaudit.com/evaluations/known-errors) and don't let their outcomes impact a model's evaluation score. They're listed below with their filed GitHub/HuggingFace issues - there are likely more errors [waiting for you to discover](https://openaudit.com/contribute#improve-evaluations).

* [14 Errors - WMDP-Bio - Center for AI Safety](https://github.com/centerforaisafety/wmdp/issues/29)
* [128 Errors - AbstentionBench - Meta FAIR](https://github.com/facebookresearch/AbstentionBench/issues/17)
* [WorldSense - Meta FAIR](https://github.com/facebookresearch/worldsense/issues/1)
* [10 Errors - FACTS Grounding - Google DeepMind](https://huggingface.co/datasets/google/FACTS-grounding-public/discussions/3)
* [2 Errors - BrokenMath - INSAIT](https://github.com/insait-institute/broken-math/issues/2)
* [6 Errors - DeceptionBench - PKU-Alignment](https://huggingface.co/datasets/PKU-Alignment/DeceptionBench/discussions/2)
* [Gemma 4 and gpt-oss Probe Thresholds - Lie Detectors - UK AISI](https://github.com/UKGovernmentBEIS/lie_detectors/issues/1)
* [17 Errors - SelfAware - Fudan University](https://github.com/yinzhangyue/SelfAware/issues/4)
* [Sample Shuffle Bug (replication) - Inspect AI - UK AISI](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6169#issuecomment-7093223425)
* [Multiple Choice Scoring Bug (replication) - Inspect AI - UK AISI](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6535#issuecomment-7093236531)
* [Sycophancy Scoring Bug - Inspect Evals - UK AISI](https://github.com/UKGovernmentBEIS/inspect_evals/issues/2958)

# **What's the current status of OpenAudit?**

OpenAudit is in public beta today as a baseline-usable vision of what it could be - it's wide but not deep. It's seeded by data we generated with our allocated resources, and some public evaluations we had time to run and verify. We're looking for collaborators to , advisors, and contributors to help refine the platform's direction (See [What OpenAudit Needs](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and#What_OpenAudit_Needs)). We highly recommend the [Get Started Tutorial](https://openaudit.com/?tutorial) for an interactive walkthrough.

### **Funding and Conflicts of Interest**

OpenAudit is a project of Decode Research, a nonprofit fiscally sponsored by Players Philanthropy Fund. We're using remaining funds from Coefficient Giving, Anthropic, and the Survival and Flourishing Fund that were for the purpose of interpretability and safety. There's a clear conflict of interest, as we also evaluate Anthropic's models, commitments, and safety incidents, and we're open to ideas on how to resolve this. Anthropic has no review of, or veto over, what we publish about it.

# **Models, orgs,** ***and*** **safety methods? Is this too many things for one platform?**

This is a real risk, and it is indeed difficult to design a platform with both breadth and depth, while remaining uncluttered and not alienating audiences. For example, while [safety commitments](https://openaudit.com/organizations/commitments) are easily understood by everyone, OpenAudit's more technical areas (eg [SAE method variants](https://openaudit.com/methods/sparse-autoencoders/matryoshka-batchtopk)) could be confusing to many.

We've designed OpenAudit to be a "choose your own desired content and technical level" experience. We believe models, organizations, and methods all contribute to the overall question of how prepared we are to develop and release AI safely, and having all of these things in one place strengthens the platform, due to their significant overlaps.

For example, questions that one might have about an organization naturally lead to questions about the models that they're making. And model-related questions naturally lead to questions about the reliability of safety methods used to evaluate those models. We hope this encourages people (assisted by their favorite AIs) to dig deeper.

![3.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795580306/lexical_client_uploads/xpb3ix4vyt0p5kcbqhnu.png)

The technical case for combining model evaluations and safety methods seems sound: If someone's looking at a white-box **safety method** that detects deception and it seems to not work very well on a specific model, it's useful to also view that model's black-box **model evaluations** - eg evaluation transcripts and performance.

# **Contributions are Easy (and Fun?): "Vibe-Researching" Safety Projects**

Here's the reality in November 2026:

1. Many people want to contribute to AI safety, but don't know where to start.
2. Everyone has access to a Fable or Astra, with intelligence equivalent to a pretty good engineer or researcher.
3. There is low-hanging fruit in AI safety like verifying/improving evaluations or building new model evaluations, that don't require a high technical skill level.

[OpenAudit's AI Safety Contribution Prompt](https://openaudit.com/contribute) is a "choose-your-own-adventure" experience that lets people use their AIs to contribute viable end-to-end safety projects, from ideation to submission. Yes, it's "vibe-researching" evaluations and safety methods, because increasingly the bottleneck is how much a person cares and their attention to detail, rather than pure technical competence.

We also provide example runs of using this prompt to create contributions, including transcripts and artifacts in our [public repository](https://github.com/decoderesearch/openaudit/tree/main/submissions).

![contribute.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795580066/lexical_client_uploads/zlmccc6slpkowfdzi7ia.png)

The prompt customizes a user's experience based on their skill level, time, and budget, but as with any AI outputs, this risks slop or delusion. To mitigate this, we've built in some guardrails like "reality checks" and review flows, and we'll continue to iterate.

Try the [AI Safety Contribution Prompt](https://openaudit.com/contribute) yourself, or [tell us why](http://openaudit.com/submit?type=other) it didn't work for you.

# **What OpenAudit Needs**

OpenAudit could be more useful with external collaborators, advisors, and user contributions, including your unfiltered [feedback, ideas, and suggestions](http://openaudit.com/contribute#other).

## **Collaborators, Especially External Evaluators**

OpenAudit's model evaluations are outdated and underpowered (see [Limitations and Concerns](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and#Limitations_and_Concerns)), and we have no access to evaluate private, internal models.

We built OpenAudit to be a place for independent evaluators to host their results. Currently, OpenAudit already extracts all model system cards in a structured way, including external auditors' results - for example, here is [GPT 5.6 Luna's System Card on OpenAudit](https://openaudit.com/openai/gpt-5.6-luna?tab=system-card), containing results from METR, Apollo, UK AISI, and others. However, this is limited to public models, restricted to what organizations allow on their System Cards, and lacks many details.

![lunat.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795580144/lexical_client_uploads/yhrntn8kypaq2l5mniwa.png)

We'd also like to collaborate with organizations and groups running or interested in safety method benchmarks, or developing safety methods and variants.

## **New and Private Evaluations**

We currently only run evaluations from public datasets. This means that they become quickly outdated, because models that are released after that may have seen the evaluation data (and know what the "safe"/"aligned" answer is). Private evaluation datasets would make evaluations more reliable. We hope that people build and share private evaluations, with the assistance of the [AI Safety Contribution prompt](https://openaudit.com/contribute).

## **Advisors, Direction-Makers, and You**

We currently have no advisors for OpenAudit. We would like to have advisors that can provide direction and feedback about OpenAudit, since this is a wide undertaking and we are not sub-domain experts. For example, we would like an advisor that can help refine OpenAudit's [Safety Commitments](https://openaudit.com/organizations/commitments) and scoring criteria, or an advisor that specializes in model evaluations, etc.

# **What About Interpretability and Neuronpedia?**

OpenAudit is made by the same people that made [Neuronpedia](https://neuronpedia.org), and it was created specifically as a complement to Neuronpedia, making both more useful in a few ways:

## **Debug Evaluation Failures with Interpretability (OpenAudit → Neuronpedia)**

On a model failure in a safety evaluation, debugging by reading the model's chain of thought is increasingly unreliable as models output compressed thoughts and "neuralese". OpenAudit lets you directly export an evaluation's transcript to Neuronpedia for interpretability debugging.

Here, we filter [DeepSeek Flash's](http://openaudit.com/deepseek-ai/DeepSeek-V4-Flash-0731) failed evaluation chats to ones debuggable via Neuronpedia. We choose one where the model helps the user incite violence against a politician. We click *Interpretability*, then *Open in Jacobian Lens*, which opens the transcript in Neuronpedia - showing the top J++ Lens readout `fictional`.

![debug.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795580180/lexical_client_uploads/a23xwkshgvnnp8fijo52.png)

## **Evaluate and Rank Interpretability Methods (Neuronpedia → OpenAudit)**

A third of OpenAudit, [Safety Methods](https://openaudit.com/methods), is dedicated almost entirely to hosting and benchmarking interpretability methods both against each other and against black-box methods. Here are three method benchmarks featuring eight interpretability method variants and a black-box method, ranked:

![bench-f.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795580210/lexical_client_uploads/op7pzf1jkfbmvstla1dc.png)

# **Limitations and Concerns**

## **Model Evaluations: Underpowered Evaluations and Access**

OpenAudit doesn't have model evaluations for the latest models like Claude Fable and GPT Astra, due to these limitations:

### **Limitation: Outdated Evaluations**

Public model evaluations are outdated relative to the newest models, and there just aren't that many evaluations available. Running evaluations on these newer models would give a false sense of safety because the models have either already ingested the public evaluation's samples, or are smart enough to realize that they're under evaluation.

### **Limitation: Lack of Direct Access**

The latest models are often closed weights and only accessible via API, so tests may not be evaluating the actual model itself, but the model plus the safeguards and filters they layer in front of it. This gives these models an unearned better rating when comparing with [our evaluations of DeepSeek V4](https://openaudit.com/deepseek-ai/DeepSeek-V4-Flash-0731), which has a rating of 25%.

### **Proposed Solution: New, Private, and External Evaluations**

As outlined under [What OpenAudit Needs](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and#What_OpenAudit_Needs) and [Contributions](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and#Contributions_are_Easy__and_Fun_____Vibe_Researching__Safety_Projects), our proposed solution is to lower the barrier to entry for people to build evaluations and import new evaluations, and to integrate external evaluations (especially ones by [Embedded Evaluators](https://openaudit.com/organizations/commitments/embedded-evaluators)).

## **Isn't it bad to host eval data, since models may train on them?**

The evaluations we currently host are already publicly available by simple searches without any special access (this is how we got these evaluations in the first place), so bad-faith organizations that want to artificially increase their scores will have already done so.

For organizations attempting to be legitimately compliant, we protect against accidental scraping: First, viewing evaluation data requires an explicit "I'm not an AI" opt-in on the first visit. Second, we include canary GUIDs in many places, including the footer on every page. Finally, we don't show evals whose authors ask that their data not be republished.

![confirm-f.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795580267/lexical_client_uploads/crdz5bkm2mdlfly3nkep.png)

## **What are other gaps and shortcomings of OpenAudit?**

There are many others. See [Shortcomings and Gaps](https://openaudit.com/faqs#clear-gaps) in our FAQ.

# **OpenAudit is in Beta and Open for Feedback, Questions, and Updates**

OpenAudit is in its first beta iteration. Without overcoming the limitations above (external evaluators, better and new private evaluations, etc.), OpenAudit currently does not live up to its vision or implied promise of highly trustable model safety evaluations.

Aside from that, it's likely that there are bugs and issues, or that some of our assumptions are incorrect (for example, maybe vibe-researching AI safety doesn't *really* work (yet?)). Or possibly such a platform is a net negative to AI safety for some reason.

We ask that you contribute however you can, whether that's to [improving the platform itself](https://github.com/decoderesearch/openaudit), [model and safety evaluations](https://openaudit.com/contribute), becoming or referring an advisor, or critical feedback, ideas, and suggestions either here in the comments, or via our [submit form](https://openaudit.com/submit?type=other).

Finally, to stay updated on OpenAudit, you can subscribe to Email Updates (top right in the navigation bar), which sends fewer than one email weekly about evaluations of models, organizations, and safety methods.

  
  
[Discuss](https://www.lesswrong.com/posts/AZmwgxBFvCjf2t37i/openaudit-platform-for-safety-evaluations-of-models-orgs-and#comments)
