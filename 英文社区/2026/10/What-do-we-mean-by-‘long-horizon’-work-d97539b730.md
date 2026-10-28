---
title: "What do we mean by ‘long-horizon’ work?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-10-28T23:47:56+08:00"
link: "https://www.lesswrong.com/posts/tvaK3hKYP7NpwQKDz/what-do-we-mean-by-long-horizon-work"
tags: ["长程任务", "延迟反馈", "基准评测"]
---

# What do we mean by ‘long-horizon’ work?

文章指出前沿实验室的长程能力基准多为多步骤可验证任务，主张真实长程工作核心是延迟外部反馈。

[阅读原文](https://www.lesswrong.com/posts/tvaK3hKYP7NpwQKDz/what-do-we-mean-by-long-horizon-work)

## 内容

**TL;DR** - The benchmarks frontier labs cite for long-horizon capability mostly measure capability on tasks involving many steps or lots of context, verifiable end states, and little external input. I argue that what defines real-world long-horizon work is delayed external feedback. That delay is where human input becomes high leverage, and it’s a constraint neither longer context nor multi-agent swarms can engineer away. I discuss this with examples like building a new, better Redis vs. running personalized lead conversion campaigns.

Earlier this month, while working on task design for scalable oversight-related problem statements, my teammates at Lossfunk and I disagreed on what are good examples of long-horizon work. I suggested “run personalized digital lead conversion campaigns,” while my more software-minded teammates recommended, “build a better and different Redis.”

This got me reading about how to define long-horizon tasks, and as it turns out, we weren't alone in our confusion.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793201123/lexical_client_uploads/hbl5gj8povpcdhwy7j0o.png)

Investor and Operator Nikunj Kothari [tweeting](https://x.com/nikunj/status/2115111451614744845?a=KBM1V0rT1IuwB9mlzsM&s=20) about how ‘long horizon’ is a concept he has heard highly varied and wildly different definitions for.

I figured the best way to resolve this confusion was to review recent model release reports and note how frontier model labs talk about the concept and the benchmarks they use to report capabilities on this front. I also reviewed additional papers I found on arXiv. My current main takeaways from my reading are:

1. There is a difference between ‘long horizon task execution’ and models with ‘long context length’ and more efficient ‘long sequence modelling’.
2. Much of the literature I reviewed defines long-horizon execution as tasks that can be broken down into many subtasks, most often sequentially, borrowing from MDP modeling and long-horizon planning in RL, or as long context and long-sequence modeling in transformer- and attention-based architectures.
3. [Chen et al. (2026)](https://arxiv.org/pdf/2608.06663), a survey of over 1500 papers, also define long-horizon as a property of the task, its required number of steps. Though they also note that the literature routinely conflates long-horizon with long-context and long-term memory, which are “logically independent axes that a single 'long-horizon' label obscures.”
4. These framings emphasize step count or context length when categorizing tasks as long-horizon, rather than delayed external feedback or goal ambiguity, which may be why credit assignment over delay in steps and the exploration/exploitation tradeoff are also emphasized as key challenges of long-horizon training.
5. This is also evident in the benchmarks most often cited by leading model providers as evidence for success on long-horizon execution. These most commonly include: [Terminal Bench](https://www.tbench.ai/benchmarks) (incl. [Terminal Bench Science](https://github.com/harbor-framework/terminal-bench-science) and [Long-Horizon Terminal Bench](https://zli12321.github.io/LHTB/)), [SWE-Bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro_public), [Frontier SWE](https://www.frontierswe.com/), [OSWorld](https://osworld-v2.xlang.ai/), [Agent's Last Exam](https://agents-last-exam.org/).
6. Most of these tasks require minimal external input, are fully digital, their measures for completion can be specified to be independently verifiable, and are long horizon either because of the number of steps involved, or because of context-length requirements.
7. Even some of the knowledge work benchmarks mentioned in model reports as support for long-horizon execution capabilities have the features mentioned above. [AutomationBench](https://github.com/zapier/AutomationBench), [Original GDPval](https://www.gdpval.dev/), and [AA-Briefcase](https://artificialanalysis.ai/articles/aa-briefcase) are all mostly bounded tasks, with task-level output assessment, in fully digital environments.
8. Most real-world knowledge work tasks are not long-horizon in the same way. They can have significantly long external feedback loops and high variance in goal and process definition, often preference-based. Moreover, a task's real-world horizon also depends on individual operators' capabilities.
9. These limitations are also acknowledged by METR, whose human-equivalent task-completion time has become a commonly used metric to characterize ‘long horizon execution’ in literature and benchmarks. They [note](https://metr.org/time-horizons/) that their human task-completion times reflect low-context humans with little prior familiarity with the project, and that their tasks do not capture the full ‘messiness’ of real-world work which requires “interacting with other people and involve[s] success metrics that cannot be algorithmically scored.” They also report that agents perform worse on messier tasks.
10. A new and emerging set of benchmarks evaluates models on messier tasks. However, they are still fairly limited, and there seems to be a divide between evaluating this kind of long-horizon capability through a human-AI interaction lens or completely autonomously. These include [FM-Bench](https://arxiv.org/pdf/2608.18423), [ApprenticeBench](https://neocognition.io/blog/apprentice-bench), [JobBench](https://job-bench.github.io/), [CoWorkBench](https://benchlm.ai/benchmarks/coworkbench), [WorkSpace-Bench](https://arxiv.org/pdf/2605.03596), [CentaurBench](https://arxiv.org/abs/2608.18554), and [WORKBank,](https://futureofwork.saltlab.stanford.edu/) a dataset of a different kind. Some of these have already been integrated into model releases like [Qwen 3.8](https://qwen.ai/blog?id=qwen3.8).
11. A lot of the other evaluation for this kind of work is being done in singular simulations internally in labs or in collaboration with industry firms, for example: [Anthropic’s](https://www.anthropic.com/claude-fable-5-1-mythos-5-1-system-card) simulations of months of user conversation for safety analysis, and [Qwen’s](https://qwen.ai/blog?id=qwen3.8) reported 10+ day autonomous coding run, work on hardware optimization spanning 500 turns, and building an ETF-rotation strategy with 300+ sub-agents.
12. Evaluations for work that depends on such external input are limited in my reading, perhaps because they require collaboration and operational capacity to validate in the real world.
13. Another interesting place to borrow the definition of long-horizon from is virtual employee companies, for example: [Salesforce](https://www.salesforce.com/blog/long-horizon-agents/) introducing their long-horizon agent Hunter, an outbound sales agent that pursues opportunities over time. Unlike the usual long-horizon metrics of “task completion time duration”, they emphasize memory, durable execution, and dynamic steering.

**I am leaning toward defining long-horizon tasks primarily as those with delayed external dependencies for input and feedback.** Long-horizon tasks might also have ambiguous goals, non-verifiable end states, reliance on large pre-existing context, and high variance in possible process approaches, but many tasks that can be completed quickly by most LLM agents today share these traits, such as writing ad copy.

Both building a better Redis and running a lead conversion campaign have many steps, ambiguous goals, hard-to-verify end states, reliance on pre-existing context, and high variance in possible process approaches. Still, they differ crucially in the source of and the delay in feedback.

With the new, better Redis, LLM agents can build tests for each module as they go, even while constrained from testing the complete product until after all the work on smaller modules is done, but this still doesn't depend on external input. In the lead conversion campaign, though, there is no way to know if a message or email worked until the customer responds which might be days or weeks later, and if the conversion goal is defined as anything more high-intent than a mere sign-up, say a purchase, the horizon for the task’s execution can go into months.  

The delay in external feedback can also make human input particularly high leverage in such long-horizon tasks, because without the feedback the agent must make assumptions that rely on ‘tacit knowledge’ and what we commonly call ‘taste’.  

[Astra’s](https://openai.com/index/gpt-6-astra/) launch post already hints at OpenAI working on model/agent behavior in similar situations, noting that “When instructions leave room for interpretation, GPT‑6 Astra is better than previous models at making the right call. It uses context to fill in routine gaps and asks focused questions when the answer could change the outcome. In Codex, it can ask asynchronously while continuing work that doesn’t depend on your reply. If you don’t respond, it proceeds with sensible assumptions where appropriate, but waits for your input on consequential decisions.”

Model companies are most likely to keep improving ‘long context’, ‘long sequence’, and ‘agentic’ capabilities, but the challenge will remain bringing these agents into real-world workflows, most of which depend on this lagging external feedback. Since I got to this defining exercise, multi-agent swarms have taken over the discourse significantly because they simplify long-context tasks very well, especially those that are parallelizable, but even swarms cannot work around the lagging external feedback constraint since it's really a limitation of the real world and not the architecture of agentic execution.

*Thanks to* [*@tokenbender*](https://x.com/tokenbender)*,* [*@himanshutwts*](https://x.com/himanshustwts)*,* [*@debadreeC*](https://x.com/DebadreeC) *and* [*@MajorTimbWlf21*](https://x.com/MajorTimbWlf21) *for sharing relevant literature and feedback on an early draft of this note.*

  
  
[Discuss](https://www.lesswrong.com/posts/tvaK3hKYP7NpwQKDz/what-do-we-mean-by-long-horizon-work#comments)
