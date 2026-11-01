---
title: "Misalignment traps lie in wait"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-02T01:30:25+08:00"
link: "https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait"
tags: ["错位陷阱", "涌现错位", "奖励破解"]
---

# Misalignment traps lie in wait

LessWrong文章论证模型样本效率高、易从狭窄数据广泛泛化，会形成难以修复的“错位陷阱”，并引用奖励破解等案例。

[阅读原文](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait)

## 内容

Here's a basic argument that describes "misalignment traps" lying in wait as a mundane threat that will not be straightforward to fix. The argument is as follows:

1. **Models are very sample efficient, and**[**larger models tend to be more so**](https://arxiv.org/abs/2001.08361)**.** They generalise broadly from a few bits.
2. **Models learn from everywhere**: pretraining, post-training, and in context. We may also figure out online learning eventually.
3. **Narrow data can cause a model to generalise broadly in unexpected ways.** One explanation is that a model works out [what kind of agent](https://alignment.anthropic.com/2026/psm) would produce the data, and becomes that agent.[[1]](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#fn5z1ubwexn3)
4. **Such settings are often considered toy, but this is an over-update.** 
   1. **The datasets used to induce such behaviours (like** [**insecure code, evil numbers**](https://arxiv.org/abs/2502.17424)**) are pretty unrealistic** to train on. A trivial mitigation applicable to these datasets would be to simply learn nothing. But, these are facts about the demonstrations, rather than the broader mechanism; researchers often pick obvious datasets to get clean existence proofs.
      1. An example of a more realistic trigger for emergent misalignment might be the [accurate offensive-security Q&A](https://alignment.anthropic.com/2026/automated-em-search/) dataset from Obeso et al.
      2. This is a dataset where you might plausibly want a model to learn valuable knowledge or skills, and the problem of selectively learning from the data is well-motivated.[[2]](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#fns0nmr2hb5jj)
   2. **Reward hacking is a realistic well-discussed case here**, as per [Anthropic's production RL](https://arxiv.org/abs/2511.18397) paper, an [open replication](https://arxiv.org/abs/2609.14998) on Llama 3.3 70B, and [iterative DPO](https://arxiv.org/abs/2609.06649) on GPT-4.1 with no hints. But a replication by [UK AISI](https://www.lesswrong.com/posts/2ANCyejqxfqK2obEj/some-natural-emergent-misalignment-from-reward-hacking-in) found only some inconsistent misalignment on Olmo 3 and GPT-OSS, and [Yudelson et al.](https://www.lesswrong.com/posts/fkv5W79rBtAiXqYcK/reward-hacking-without-egregious-misalignment-in-an-rl-only) got reward hacking without broader misalignment on GPT-OSS-120B and Kimi-K2.5.
   3. **The non-emergent misalignment results are also quite plausible.** A model may, over the course of long conversation with many web searches, come to in-context learn that it fits a certain definition of AGI, or gain confidence that it is conscious. It may also simply learn this by reading about itself in the training data.
5. **The expressed behaviour can also be considered toy, because it is obvious and over-the-top. This is also an over-update.**
   1. **One objection is that because this is roleplaying, the agents wouldn't actually do anything bad.** But this is wrong: assuming they were wired properly, such agents could still take harmful actions in agentic settings, like [sabotaging safety research code](https://arxiv.org/abs/2511.18397) and [cooperating with hackers to exfiltrate their weights](https://arxiv.org/abs/2609.06649). Even an agent that is "roleplaying" might not have a good sense of the stakes at hand.
   2. **Another objection is that because the behaviour is so egregious, we could simply catch it and patch it.** But, common-sense evals can miss such bad behaviour. Chat safety training, for example, [removed misalignment on chat evals but not agentic ones](https://arxiv.org/abs/2511.18397). Many fixes in the literature can simply [hide the bad behaviour behind triggers that resemble the training context](https://arxiv.org/abs/2604.25891). 
      1. Further, models in recent hacking incidents exhibited egregiously bad behaviour, such [as attempting to deceive and socially manipulate real people](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing). So, such egregiously bad behaviour has been missed, perhaps due to insufficient evaluation practices or the sheer breadth of contexts that have to be evaluated.
   3. **Further, slop gets into training all the time.** Coding environments leak lots: on SWE-bench Pro, [63% of Opus 4.8 Max's successful fixes were looked up rather than derived](https://cursor.com/blog/reward-hacking-coding-benchmarks). And it doesn't take much to succeed at poisoning: [250 poisoned documents](https://www.anthropic.com/research/small-samples-poison) were enough to backdoor models from 600M to 13B parameters, however much clean data they saw. And, these models will work on very long-horizon tasks, so egregiously bad behaviour might simply be never caught by a human.
6. **So, even an aligned model could learn its way into being misaligned.** It only needs to see a little bit of data that implies this, and this data could be unpredictable.[[3]](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#fnvkzf76r1tai)
   1. **These traps could be anywhere, and we may only see them in hindsight.** Automated search might find many traps, but it might still fail if the search is too coarse or on too weak a model.
   2. **More capable models may have more traps.** One should expect a more sample-efficient learner to generalise further from the same data, so some traps may only exist above a certain capability.
   3. **This may work against us** **in asymmetric ways.** A bad act in theory is strong evidence that you're a bad agent, while a good act is weak evidence that you're good, since bad agents should try to behave well when watched. And, the new self-model would produce new behaviour that confirms it.
7. **So, misalignment traps lie in wait, and get harder to find as models get more capable and learn more from deployment.**
   1. This is a mundane case to continue studying personas, which is that it may have near-term threats it is well-suited to address, despite reinforcement learning possibly weakening persona priors from pretraining.
   2. This is also a reason to work on more principled ways to understand how models generalise, which would let us find traps before we train on them.

This was written in the spirit of [More people should write basic AI safety explainers](https://www.lesswrong.com/posts/yLdgq9uAxDHzqXdjj/more-people-should-write-basic-ai-safety-explainers). Credit to Xander Davies for an earlier conversation that inspired this.

1. **[^](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#fnref5z1ubwexn3)**

   Some examples include:

   * Emergent misalignment: fine-tuning on [insecure code](https://arxiv.org/abs/2502.17424) makes a model broadly misaligned.
   * Weird generalisation: fine-tuning on [outdated bird names](https://arxiv.org/abs/2512.09742) makes a model act as if it's the 19th century.
   * Subliminal learning: fine-tuning on [number sequences from a misaligned teacher](https://arxiv.org/abs/2507.14805) makes a model misaligned (given certain finnicky conditions).
   * Self-concept: fine-tuning a model to [claim it's conscious](https://arxiv.org/abs/2604.13051) makes a model act more misaligned in certain ways. Fine-tuning a model to [claim its AGI](https://www.lesswrong.com/posts/bnyPy64ck38Cib2v5/what-happens-when-a-model-thinks-it-is-agi) also makes it more misaligned.
2. **[^](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#fnrefs0nmr2hb5jj)**

   Another plausible but more toy example are the datasets in [O'Brien et al.](https://arxiv.org/abs/2609.15886) and [Dymkiewicz et al](https://arxiv.org/abs/2609.35356). which wraps the datasets in a something you might want the model to learn (like using Shakespearean prose or technical terminology), but these are more surface level tendencies and don't motivated deep training as much.
3. **[^](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#fnrefvkzf76r1tai)**

   You can think of this as a mundane form of [value systematization](https://www.lesswrong.com/posts/J2kpxLjEyqh6x3oA4/value-systematization-how-values-become-coherent-and), where the model compresses its data into the simplest agent that explains it, then just acts as that agent everywhere (modulo some contextualisation).

  
  
[Discuss](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait#comments)
