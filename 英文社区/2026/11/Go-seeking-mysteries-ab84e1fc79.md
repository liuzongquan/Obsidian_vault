---
title: "Go seeking mysteries"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-11-26T22:50:57+08:00"
link: "https://www.lesswrong.com/posts/f5r7FpLWiFQ7aeJu9/go-seeking-mysteries"
tags: ["mystery-seeking", "对齐研究", "涌现失准"]
---

# Go seeking mysteries

LessWrong文章提出寻找反常现象的研究路线，主张对齐研究应主动挖掘简单而意外的现象。

[阅读原文](https://www.lesswrong.com/posts/f5r7FpLWiFQ7aeJu9/go-seeking-mysteries)

## 内容

I think an impactful line of research would be to hunt for unexplained phenomena: simple things that are surprising and interesting, given the most parsimonious explanation of the data. Let’s call this **mystery-seeking**.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795704611/lexical_client_uploads/msdha4zxmjzq3dxbka3c.png)

MS Paint drawing by Opus 5.5.

I also think this is differentially good for empirics-focused, junior researchers to work on. One of the most important and difficult-to-solve bottlenecks in alignment research is senior researchers who have taste. Mystery-seeking both avoids the problem of requiring deep theoretical agendas, and is conducive in forming a research agenda you can own.

### What do I mean by this?

The clearest way to draw this out is to give some uncontroversial exemplars of this type of work.

* The work of [Truthful AI](https://truthful.ai/) is probably archetypal here. 
  + In [emergent misalignment](https://arxiv.org/abs/2502.17424), GPT-4o was fine-tuned to write insecure code without telling the user, and it generalised to broader misbehaviour, which was surprising.
  + In [subliminal learning](https://arxiv.org/abs/2507.14805), a teacher model that likes owls generates sequences of plain numbers, which causes student models (sharing the same base) to also like owls, which is surprising.
  + [Value leakage](https://arxiv.org/abs/2607.14345) and [weird generalisation](https://arxiv.org/abs/2512.09742) are also examples of this.
* The [eval awareness paper](https://arxiv.org/abs/2505.23836?) is another example of this: large language models often know, from subtle cues, that they are being evaluated. This is pretty obvious now, but the mechanisms behind it are quite mysterious.
* [Steering vectors](https://arxiv.org/abs/2308.10248) were also surprising, as [Alex Turner points out.](https://www.lesswrong.com/posts/dqSwccGTWyBgxrR58/turntrout-s-shortform-feed?commentId=wKJSBScx4yrMGwSxi) At the time it was pretty reasonable to expect that changing high-level behaviour such as sentiment should require training, yet you could do it flexibly and composably with relatively simple activation vectors.
* I think the spiritual bliss attractor ([Claude Opus 4 system card](https://assets.claude.com/4263b940cabb546aa0e3283f35b686f4f3b2ff47.pdf)) is another example, where models tend to converge to loopy text about eternal love and nirvana, after enough self-talk. This is surprising! Why do they end up like this, and not incoherent in some other way?
* [Self-fulfilling misalignment](https://www.lesswrong.com/posts/QkEyry3Mqo8umbhoK/self-fulfilling-misalignment-data-might-be-poisoning-our-ai) is another one, which was easily verified in [the alignment pretraining paper](https://arxiv.org/abs/2601.10160): the presence of discourse about AIs being misaligned makes them behave worse.
* I also tried to do this type of work, showing that models could be aware when [you prefilled off-policy text](https://arxiv.org/abs/2606.12747), and could be easily trained to be [aware when steered](https://arxiv.org/abs/2511.21399). I felt I did a reasonable job!

Systematizing, a good mystery-seeking paper discovers **an exciting phenomenon that resists simple explanation.** Let’s unpack this, since that’s not that straightforward! This definition has 3 components: [exciting], [phenomenon], and [resists simple explanation].

* Your work must be exciting, which means it’s in a field that captivates the public imagination. It must be relevant to something they care about, or contain technical complexity in a way that’s intrinsically interesting. Obviously, alignment is important, but not all aspects of it are equally important. Some papers deal with the safety of very narrow slices, or deal with problems that are essentially solved or unsolvable, which are unexciting.
  + One negative example: marginal improvements in tamper robustness and unlearning for open-weight models. Unless there is some huge paradigm changing work here, my intuition is that attacker control is too strong and you’d either need to do large scale filtering or work at the level of regulation to make progress on risks here.
  + Another negative example: trying to measure some grandiose, high-level alignment property (like corrigibility or scheming) but only doing evaluations on small, almost incoherent models.
* Your work must concern a phenomenon, which means you can coherently describe what you’re measuring, it must be robust, legible, easy to observe. A reader should be able to look at a transcript and say: hey, that’s weird! It must not map on trivially as “this phenomenon, but for something else” because then it wouldn’t be discovering it (but some versions of this are still good, like if that setting is exciting or load-bearing in some way).
* Your work must resist simple explanations, which means that you must carefully control for the most simple and dumb explanation one can come to given the data. This is to show that you are actually seeing the phenomenon you’re seeing, and that you are justified in calling it unexplained. In papers that get a model to introspect on steering, some simpler explanations one needs to control for are “this steering vector just makes the model pick the first answer”, “the model just answers this for any random vector with sufficient magnitude”, “the model is reading its own steered text and continuing from there”. If you’ve come up with many simple baselines and apply a [fine-cuts lens](https://seeingtruly.substack.com/p/sfmaxxing-part-2), but it still exists, you’ve got something exciting!

One heuristic I use when I want to do this type of paper is to ask a broad sweep of people what they predict the outcome of an experiment to be, or if they think this conclusion would be surprising. You want the answers to be bimodally split between “that’s obvious” and “that’s impossible”, that is the answers being closer to the extremes. You don’t want the answers to be in the middle. This was how we came up with [Consistency Training Can Entrench Misalignment](https://arxiv.org/abs/2606.03810): if you encourage some type of consistency in your model (in an unsupervised way), and it’s already misaligned, would it make it more or less misaligned? People seemed split on this, so we went ahead and showed it was a mess. You want a paper that’s at the core of an [interesting tension](https://davidafrica.substack.com/p/people-should-resolve-tensions-in).

So, it’s actually not that simple to come up with these types of papers, as the definition can be quite deep! But that’s fine, if such papers were easy to do, they wouldn’t be worth doing. 

### Why should you do this?

Often, this work is simply useful and has led to useful work: it seems like emergent misalignment helped us understand something about persona-based generalisation in LLMs. Eval awareness was caught somewhat early, before it seemed to confound every behavioural audit (although we weren’t able to avoid worsening it in time, but the advance warning was probably useful). These phenomena can often be central objects of interest to the broader community.

Further, if you think about it, the fear around recursive self-improvement (RSI) and sharp left turns rests pretty heavily on unknown unknowns: there will be covert [side channels we didn’t think of](https://www.lesswrong.com/editPost?postId=7wzWuLP3HhyBLmKfo&key=46a14a63d57479687e7a35c3e9eb5a), there will be latent capabilities [we didn’t elicit hard enough](https://arxiv.org/abs/2608.21664), there will be [misalignment traps we don’t know of](https://www.lesswrong.com/posts/o9CYcjZDqCQf5qeJy/misalignment-traps-lie-in-wait). When the automated alignment researchers begin to whirr and iterate at rapid pace, our surface area for unknown unknowns will blow up but our automated evals (especially if LLM fuzzy judgement remains highly correlated) will only catch a narrow slice. One could think of mystery-seeking as a way of stress-testing reality for weird things now, while our fuzzy judgement is still informative.

Further, this work is also energizing and inspiring, more likely to snipe people outside to work on this. Clean problem formulations are a good way to get people from other deep backgrounds [with their own expertise](https://www.lesswrong.com/posts/cWFsCFyCttsiJwn2j/bringing-more-expertise-to-bear-on-alignment) to apply their deep knowledge! And, it’s fun.

However, the main reason I claim we should do this is that curiosity-based research is valuable!

One thing I notice in many AI safety papers is that they are **incremental-slop**: taking a thin slice out of something, like unlearning, or jailbreaks, or preventing emergent misalignment, or having a slightly better probe. They’ll make a marginal improvement to the algorithm, or apply a method to a new dataset or language or domain, or show that this phenomenon is not that sound in some way. They stack and compose methods to get a towering and complicated thing, which moves the number up higher. Many of these papers are incremental and unimaginative: they might be good to get into a main conference, but will have ~0 impact in the minds of people or alignment more broadly.

The problem is not that they are engineering-themed. On the contrary, engineering-themed papers are great, exciting, and hard to do. Something as simple as “do probes *really* work in production?” or “ok, but why do LLMs get incoherent in long long contexts?” would be really valuable. The problem is that incremental-slop is unambitious, failing to bring understanding. It lacks curiosity!

If you think about how pre-paradigmatic sciences hurtle towards maturity, their scientists did lots of weird things. I thought Gemini 4 Carbon summarized this really well:

*Before physics had Maxwell’s equations or quantum mechanics—and before biology had molecular genetics—researchers couldn’t just sit in an armchair and deduce grand unified theories, nor did they make progress by optimizing steam engines by 1%. They did natural history and anomaly-hunting: rubbing amber on fur, watching frog legs twitch, noticing weird spectral lines, and isolating phenomena in clean glass tubes until their existing mental models broke.*

Right now, alignment is thoroughly pre-paradigmatic. But we don’t have the luxury of years of pre-infusion: we must rapidly, aggressively, and furiously collect empirical observation to force theorists to step back and systematize. Good mystery provides stimulus for good theory to arise.

I don’t think everyone should do this. But it seems reasonable to say that junior researchers without a clear theory background would be differentially good here. Why?

* It doesn’t require lots of pre-reading, and readily admits agency, human effort.
* It builds crucial skills related to taste: looking at the data, doing a good lit review to figure out what would be considered “unexplained” or “weird”, and getting good at [predicting the outcomes of experiments](https://www.alignmentforum.org/posts/Ldrss6o3tiKT6NdMm/my-research-process-understanding-and-cultivating-research).
* One can come in without preconceived notions of what’s possible or impossible, which can allow you to [overturn widely held beliefs with careful observation](https://honorscollege.rutgers.edu/features/undergraduate-upends-40-year-old-data-science-conjecture).

### How might you go about doing this?

* Here’s one overarching piece of advice: keep it simple, stupid. The more complicated your setup is, the more likely a result comes from a bug in your harness or an artificial choice of dataset. You should think of yourself as having a **complexity budget,** and spend most of that on baselines, ablations, ruling out confounds. Also, the simpler your setup is, the less ablations you have to do!
* Here’s another overarching thing: you want to look at the data. Just, please look at the data. Talk to your model organism. You form a tactile sense of what’s wrong, and avoid deferring to a model explanation, which can miss crucial details. Smushing 5000 rollouts into a line graph can average out all the interesting bits!

Some specific suggestions where to look:

* Simple things that go wrong with well understood pipelines. Take the standard training pipeline that many people run every day: SFT, DPO, RLVR, MOPD, etc. Do your [capabilities homework](https://www.lesswrong.com/posts/dYnhhTxoDj3fuCxLB/do-your-capabilities-homework). Then, poke at edge cases where we might be making implicit assumptions.
* Simple ways that things could go speculatively wrong in the future. There are many theoretical alignment problems that don’t have clear demonstrations or settings yet. Why? Are the models not yet ready? What happens when a model gets a chance in a setting with realistic self-evaluation (unlike this paper, which uses [unrealistic self-evaluation](https://arxiv.org/abs/2511.23092))? Or, take [value systematization](https://www.lesswrong.com/posts/J2kpxLjEyqh6x3oA4/value-systematization-how-values-become-coherent-and). What’s the right framework to observe messy, context-dependent heuristics crystallizing into something coherent all of a sudden? Is current reward-seeking behaviour an example of that?
* Folklore people take for granted. People say: RLVR only sharpens base-model capabilities, post-training washes out pre-training, prefill is really strong in shaping model default behaviour. Really? When? I’m sure there are many facts we treat as common sense that are actually wrong: a form of alignment zero-day we can aggressively patch.

### When shouldn’t you do this?

As I said, not everyone should work like this. Conditioned on doing safety/alignment research (I don’t have strong takes on this vs. other things that I don’t have experience on, like comms or deep policy or something), there are some cases where you might want to do something else:

* You have a clear bet that you think might solve a core piece of alignment. Go execute on that!
* You’re building some important load-bearing piece of infrastructure. Go do disciplined engineering for control harnesses, or build public understanding through embedded evaluation, or something else really impactful!
* You aren’t willing to throw away dead ends. Mystery-seeking is high variance, and will require you to kill your darlings. You have to drop things that aren’t a hell yes, but you might also have to drop a hell yes that isn’t a yes. Rough!

Still, if you’re early, and empirically minded, and trying to build research taste (as I imagine most are), give this a go for a month or two!

  
  
[Discuss](https://www.lesswrong.com/posts/f5r7FpLWiFQ7aeJu9/go-seeking-mysteries#comments)
