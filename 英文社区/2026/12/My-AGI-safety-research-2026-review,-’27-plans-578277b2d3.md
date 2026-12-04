---
title: "My AGI safety research: 2026 review, ’27 plans"
source: "AI Alignment Forum"
category: "英文社区"
score: 72
published: "2026-12-04T23:11:24+08:00"
link: "https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans"
tags: ["AGI安全", "研究回顾", "威胁模型"]
---

# My AGI safety research: 2026 review, ’27 plans

研究者发布 AGI 安全研究年度回顾与 2027 计划，阐述其关于类脑通用学习算法的威胁模型。

[阅读原文](https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans)

## 内容

*Previous:* [*2025*](https://www.lesswrong.com/posts/CF4Z9mQSfvi99A3BR/my-agi-safety-research-2025-review-26-plans)*,* [*2024*](https://www.lesswrong.com/posts/2wHaCimHehsF36av3/my-agi-safety-research-2024-review-25-plans)*,* [*2022*](https://www.lesswrong.com/posts/qusBXzCpxijTudvBB/my-agi-safety-research-2022-review-23-plans)

*“Our greatest fear should not be of failure, but of succeeding at something that doesn't really matter.” –*[*attributed to DL Moody*](https://www.goodreads.com/quotes/390887-our-greatest-fear-should-not-be-of-failure-but-of)

*JASON: “We can get mythical animals? Maybe I’ll get a [robustly positive AI x-risk intervention].”*  
*ELEANOR: “[Robustly positive AI x-risk interventions] are real.”*  
*JASON: “That’s the spirit, Eleanor. They’re real to me too.”*  
*–After a* [*The Good Place meme*](https://x.com/LinchZhang/status/1709002088532025721/)*by* [*@Linch*](https://www.lesswrong.com/users/linch?mention=user)

# 1. Background & threat model

*(copied from last year, with minor updates)*

The main threat model I’m working to address is the same as it’s been since I was hobby-blogging about AGI safety in 2019. Basically (see [“Foom & Doom 1” (2025)](https://www.lesswrong.com/posts/yew6zFWAKG4AGs3Wk/foom-and-doom-1-brain-in-a-box-in-a-basement)), I think that:

* The “secret sauce” of human intelligence is a big [uniform-ish](https://www.lesswrong.com/posts/wBHSYwqssBGCnwvHg/intro-to-brain-like-agi-safety-2-learning-from-scratch-in#2_5_3__Uniformity__evidence) learning algorithm centered around the cortex;
* This learning algorithm is different from and more powerful than LLMs;
* Nobody knows how it works today;
* Someone someday will either reverse-engineer this learning algorithm, or reinvent something similar;
* And then we’ll have Artificial General Intelligence (AGI) and superintelligence (ASI).

I think that, when this learning algorithm is understood, it will be easy to get it to do powerful and impressive things, and to make money, as long as it’s weak enough that humans can keep it under control. But past that stage, we’ll be relying on the AGIs to have good motivations, as opposed to being egregiously misaligned, ruthlessly pursuing long-term goals that seem bizarre and pointless, and quietly plotting to wipe out humanity and run the world by themselves. Alas, I claim that the latter kind of motivation is exactly what we should expect to occur, in the absence of yet-to-be-invented techniques to avoid it (see §3.3 below). As an LLM might say: *Brain-like AGI is not a plan — it’s a threat model.*

Inventing those yet-to-be-invented techniques constitutes **the technical alignment problem for brain-like AGI**. That’s the main thing I’ve been working on since I’ve been in the field. See my [“Intro to Brain-Like-AGI Safety” (2022)](https://www.lesswrong.com/s/HzcM2dkCq7fwXBej8). Solving this problem is [far from sufficient](https://www.lesswrong.com/posts/btHmC88KCZdzimBCM/steve-byrnes-s-shortform?commentId=vzWgcoP3isSBQbDbe) to avoid human extinction from AGI, but it’s necessary if we build AGI at all. And building AGI *sooner or later* [seems](https://www.lesswrong.com/posts/yew6zFWAKG4AGs3Wk/foom-and-doom-1-brain-in-a-box-in-a-basement#1_6_1_I_m_broadly_pessimistic_about_existing_efforts_to_delay_AGI) all-but-certain. Forever is a long time.

I think of brain-like AGI as belonging to the broad algorithm class known as “model-based reinforcement learning (RL) agents”. I mean this in a very broad and literal sense: There’s RL, in the original psychological sense ([Thorndike’s Law of Effect](https://en.wikipedia.org/wiki/Law_of_effect)); for example, if you eat a really yummy meal, then you’ll probably want to go back to that restaurant again. And this RL system is in turn connected to a model-based search and planning system, in the sense that, if you’re trying to go back to the restaurant again, you’ll do that by wielding your sophisticated model of the world to make a plan, which might involve booking a reservation online, checking the bus schedule, and so on.

More on my path-to-impact

* **Why work on that, rather than LLMs?**
  + My diplomatic answer is: we don’t have AGI yet ([by my definition](https://www.lesswrong.com/posts/nQH2GhkmSmHoCAN8R/what-do-i-mean-by-artificial-general-intelligence)), and thus we don’t know for sure what algorithmic form it will take. So we should be hedging our bets, by different AGI safety people contingency-planning for different possible AGI algorithm classes. And the brain-like model-based RL scenario seems *even more* under-resourced right now than the LLM scenario, by far.
  + My undiplomatic answer is: It’s hard to be certain, but my belief is that LLM-like training paradigms are not on the path to (my definition of) AGI. They will lead to ever-more-amazing tools and idiot-savant agents, but not a new intelligent species that could run the world perpetually by itself. And then eventually, for better or worse, the brain-like approaches will come online.
* **How might my ideas make their way from blog posts into future AGI source code?** Well, again, there’s a scenario (threat model) for which I’m contingency-planning, and it involves future researchers who are inventing brain-like model-based RL, for better or worse. Those researchers will find that they have a slot in their source code repository labeled “reward function”, and they won’t know what to put in that slot to get good outcomes, as they get towards human-level capabilities and beyond. During *earlier* development, with rudimentary AI capabilities, I expect that the researchers will have been doing what model-based RL researchers are doing today, and indeed what they have *always* done since the invention of RL: messing around with obvious reward functions, and trying to get results that are somehow impressive. And if the AI engages in specification gaming or other undesired behavior, then they turn it off, try to fix the problem, and try again. But, as I discuss in [“RL & search is a terrifying way to build AGI”](https://www.lesswrong.com/posts/KHyBocZncAmtu4Jbc/rl-and-search-is-a-terrifying-way-to-build-agi-an-faq), that particular debugging loop will eventually stop working, and instead start failing in a catastrophically dangerous way. Assuming the developers notice that problem before it’s too late, they might look to the literature for a reward function (and associated training environment etc.) that will work in this new capabilities regime. Hopefully, when they go looking, they will find a literature that will *actually exist*, and be full of clear explanations and viable ideas. So that’s what I’m working on.

# 2. A research direction: Deeply understand human social instincts, and see if something like that would help for technical alignment

Brain-like AGI would include a model-based RL system (see above), tied to a reward function. To a first approximation, AGI capabilities progress depends on the former, and AGI alignment progress on the latter. In the case of humans, the reward function (“innate drives”) includes not only hunger drive and so on, but also some *social* drives that make us care about each other, and about our pets, and about morality and justice and so on. At least sometimes. I’ve long been interested in the research direction of understanding these social drives: what makes them tick? Why do they have the consequences that they have? That deep understanding could then be applied to the question of how to align a brain-like AGI. I expect that a good solution would share some commonalities with what’s happening in human brains, but also have many non-biomimetic aspects. Either way, understanding what’s going on in human brains would be a step in the right direction.

Why is this general research direction promising? Well, humans are no angels, but we’re also not 100% ruthless sociopaths all the time, the way I expect AGI to be (in the absence of revolutionary new ideas, see §3.3 below). So at least it’s an intriguing case study.

More importantly, if it’s possible for humans to chart a path to a good future, then it’s presumably also possible for sufficiently human-like AGIs to chart a path to a good future. Or if it’s *not* possible for humans to chart a path to a good future, then we’re screwed no matter what. So the basic technical research direction seems like it kinda *has* to work, at least in principle, if anything will.

Historically, I’ve flipped back and forth between the two sides of this research program—understanding social drives, versus thinking directly about AGI alignment—based on what I felt were the most urgent bottlenecks in my understanding. I’ve always done plenty of both, but loosely speaking the chronology is:

* I was disproportionately focused on neuroscience from my entry into this subfield (2019 as a hobby, 2021 full-time) until the end of 2024, culminating in [“Neuroscience of human social instincts: a sketch” (2024)](https://www.lesswrong.com/posts/kYvbHCDeMTCTE9TAj/neuroscience-of-human-social-instincts-a-sketch), which I saw as my long-sought-after foot-in-the-door towards understanding human social drives.
* Then I was disproportionately focused on thinking *directly* about AGI alignment from late-2024 until mid-2026, culminating in [“Notes on technical alignment via human-like social drives”](https://www.lesswrong.com/posts/rKdS7i4StaMmFzYRo/notes-on-technical-alignment-via-human-like-social-drives) in July.
* By that point, I had a better understanding of which aspects of neuroscience I needed to understand better in order to make further progress on the alignment problem. So since July I’ve pivoted back to spending disproportionate energy in the neuroscience world.

# 3. More details: how did I spend my time in 2026?

## 3.1 Thinking directly about how to solve AGI technical alignment via human-like social drives

As mentioned above, this was the main thing I worked on for the first half of the year (continuing work from previous years).

I wrote two little self-contained posts along the way:

* [**“Empowerment, corrigibility, etc. are simple abstractions (of a messed-up ontology)”**](https://www.lesswrong.com/posts/vzHtHHBJoKATi5SeK/empowerment-corrigibility-etc-are-simple-abstractions-of-a)**(May)** [an [award-winning post](https://www.lesswrong.com/posts/3uJqhrC2idf4eNj5h/corrigibility-prizes-for-existing-work)!]

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/836d5e0d535fda6a7805923a9db96feecbfccbddc3bb6e76e701062f925878ef/bpd28s00fkolhpuisova)

Illustration of how “advice” and “manipulation” can be an [emotive conjugation](https://en.wikipedia.org/wiki/Emotive_conjugation). From [“Empowerment, corrigibility, etc. are simple abstractions (of a messed-up ontology)”](https://www.lesswrong.com/posts/vzHtHHBJoKATi5SeK/empowerment-corrigibility-etc-are-simple-abstractions-of-a)

* [**““Act-based approval-directed agents’, for IDA skeptics”**](https://www.lesswrong.com/posts/RKtTi82t8X8TQy5FX/act-based-approval-directed-agents-for-ida-skeptics) **(March)**

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/35b2291ce188498031d2aa734752adf64d0dccd0f7254c3481b76aef1aab987e/lumab5dxrdjn0oy3binm)

Illustration of [@abramdemski](https://www.lesswrong.com/users/abramdemski?mention=user)’s “hard problem of wireheading” and what to do about it. From [“‘Act-based approval-directed agents’, for IDA skeptics”](https://www.lesswrong.com/posts/RKtTi82t8X8TQy5FX/act-based-approval-directed-agents-for-ida-skeptics)

…But most of my thoughts were not self-contained, so I wound up throwing a ton of stuff into my progress report mega-post:

* [**“Notes on technical alignment via human-like social drives”**](https://www.lesswrong.com/posts/rKdS7i4StaMmFzYRo/notes-on-technical-alignment-via-human-like-social-drives) **(July)**

Overall, I’m happy about my progress! There were a bunch of things that I was confused about at the beginning of 2026 (to say nothing of 2025), that I feel like I understand much better now.

(…Of course, I still don’t have a plan for technical alignment…)

Separately, also in this category, I wrote a very quick post [**“In (highly contingent!) defense of interpretability-in-the-loop ML training”**](https://www.lesswrong.com/posts/ArXAyzHkidxwoeZsL/in-highly-contingent-defense-of-interpretability-in-the-loop) **(February)**, while that topic was briefly [in the news](https://x.com/_a9lim/status/2077097652907606392).

## 3.2 New neuroscience & psychology stuff

As mentioned above, after that progress report mega-post above, I briefly caught up on my to-do list, then switched over to solving some of the neuroscience and psychology puzzles that I had now come to recognize as critical for thinking about alignment. That’s the main thing that I’ve been doing for the last four months.

I’ve made progress! The fruits of it will be a ≈12-post series covering a wide variety of topics: anxiety, dissociative episodes, sex differences, alexithymia, and more, including four posts about autism and a heavily-revised “version 2” of my [“Awakening / Enlightenment / PNSE” post from 2024](https://www.lesswrong.com/posts/GvJe6WQ3jbynyhjxm/intuitive-self-models-6-awakening-enlightenment-pnse).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/61ebd1b270594c231adedf53aa349b4bc49b915c7adcb2d0ee6f14ee7d14d018/yip2wgjuaef9rthmwyvx)

This image is from [“Notes on technical alignment via human-like social drives”](https://www.lesswrong.com/posts/rKdS7i4StaMmFzYRo/notes-on-technical-alignment-via-human-like-social-drives); the phrase “internal cross-talk thing” (bottom center) was an intentionally-vague placeholder, because I was confused about it at the time. But in the past few months I’ve made progress!

I’m still finalizing that series for publication, and then I’ll serialize it over the course of the next couple months. So I guess it’ll have to go in the 2027 review, sorry. (Reach out if you’re impatient; you can be a test-reader!)

## 3.3 Explaining why (and when) we should expect egregiously misaligned ruthless sociopath AGI

Way back in the pre-LLM days, it was widely and correctly understood (at least among AI alignment researchers) that if you trained an AI from scratch purely using reinforcement learning and/or model-based search and planning, then you’ll get a ruthless sociopathic AGI, one with callous indifference to whether humans (including its own programmers and users) live or die, one that ruthlessly pursues goals that we would find bizarre and pointless. Or at least, that’s what you’ll get in the absence of revolutionary new technical alignment ideas (which of course I’m trying to develop).

(The cursed category of “pure RL / search / planning algorithms” includes not only traditional AI research efforts like [Sutton’s](https://oaklab.ai/), [Silver’s](https://www.ineffable.ai/), [LeCun’s](https://en.wikipedia.org/wiki/Advanced_Machine_Intelligence_Labs), etc., but also “brain-like AGI”, the main threat model I work on.)

…Then along came LLMs, for which this argument doesn’t (directly) apply, because their training also involves (what I call) [“true” imitative learning](https://www.lesswrong.com/posts/bnnKGSCHJghAvqPjS/foom-and-doom-2-technical-alignment-is-hard#2_3_2_LLM_pretraining_magically_transmutes_observations_into_behavior__in_a_way_that_is_profoundly_disanalogous_to_how_brains_work), in addition to the RL / search / planning. And indeed, for all their issues, I think it’s safe to say that LLMs of today are less than 100% egregiously misaligned ruthless sociopaths.

So that whole (correct) line of pessimistic thinking from the Olden Days has somewhat faded from collective memory, even within the alignment community, let alone among AI researchers more broadly.[[1]](https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans#fn3caylgi7j1w) As someone specializing in RL / search / planning, I have taken it upon myself to re-explain these old ideas to new audiences. And I continued this effort in 2026.

My best current explanation of this topic (tell your friends!) is:

* [**“RL & search is a terrifying way to build AGI (an FAQ)”**](https://www.lesswrong.com/posts/KHyBocZncAmtu4Jbc/rl-and-search-is-a-terrifying-way-to-build-agi-an-faq) **(July)**

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/5e2da11da1078cb33bdd58704ee1c2441f7b58f73c1dd26a5286ea7e5335a6b1/dkstnoc87wff9839cxvs)

Illustration of some of the many techniques in the genre of RL / search / planning (right), along with the correct emotional response of abject terror (left) at the possibility that any combination of these might lead to AGI. From [“RL & search is a terrifying way to build AGI (an FAQ)”](https://www.lesswrong.com/posts/KHyBocZncAmtu4Jbc/rl-and-search-is-a-terrifying-way-to-build-agi-an-faq)

Other related posts from the past year are:

* [**“Why we should expect ruthless sociopath ASI”**](https://www.lesswrong.com/posts/ZJZZEuPFKeEdkrRyf/why-we-should-expect-ruthless-sociopath-asi) **(February)**

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/88b76cf8ef6621abadbf1111280429ad5f0b63bc51c8e7b8faeb8fc4335dee03/qrgngwccvdnljke1nxum)

From [“Why we should expect ruthless sociopath ASI”](https://www.lesswrong.com/posts/ZJZZEuPFKeEdkrRyf/why-we-should-expect-ruthless-sociopath-asi)

* [**“Four LLM loss functions → four flavors of LLM misalignment”**](https://www.lesswrong.com/posts/GRmvZsHXH4vaijPMv/four-llm-loss-functions-four-flavors-of-llm-misalignment) **(August)**

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/e2dc5eff08832da34c3198551831794def9a033b938439ea6f139ff95fcaf77e/jtuijdtcfgipfwcbiagq)

The upshot of [“Four LLM loss functions → four flavors of LLM misalignment”](https://www.lesswrong.com/posts/GRmvZsHXH4vaijPMv/four-llm-loss-functions-four-flavors-of-llm-misalignment)

(Naturally, my most upvoted post ever is that last one, the one I wrote on my day off, in an hour or two, while getting constantly pestered by my kid. Shrug.)

To be clear, I’m not an extremist here. I think we should be exactly the right amount of terrified about egregiously misaligned ruthless sociopath AGIs. Almost everybody is under-terrified, so that’s what I spend most of my time yelling about. But I think a *few* people go too far in the other direction, and then I find myself argue on the other side, such as in these two 2026 posts:

* [**“Sympathy for both sides of the egregious misalignment debate”**](https://www.lesswrong.com/posts/DZaZ3fqHnvfLCftPu/sympathy-for-both-sides-of-the-egregious-misalignment-debate) **(June)**
* [**“Some ‘coherence arguments’ are two different things in a trenchcoat”**](https://www.lesswrong.com/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a) **(November)**

## 3.4 LLMs

LLMs are not a major research interest of mine. I mostly want to leave that topic to others. However, as you might have already noticed, my attempts to stay out of that discussion have been less than entirely successful.

For example, one thing that happened three times this year is: I want to say something that applies to brain-like AGI but doesn’t apply to LLMs. And then I’ll get a bunch of complaints that what I said must be wrong, because it doesn’t apply to LLMs. (Or I’ll preemptively anticipate that I *will* get a bunch of complaints.) So I also dash off a little side-post explaining something about how I think about LLMs, which clarifies why LLMs are in fact a very different situation, such that my main argument would not apply to them. …And then 10× more people wind up reading my quick little side-post than the main thing that I had been intending to say. Oh well, shrug.

So, here are five more low-effort LLM posts from 2026, in addition to the one in the previous subsection:

* [**“The nature of LLM algorithmic progress (v2)”**](https://www.lesswrong.com/posts/sGNFtWbXiLJg2hLzK/the-nature-of-llm-algorithmic-progress-v2) **(February)**
* [**“You can’t imitation-learn how to continual-learn”**](https://www.lesswrong.com/posts/9rCTjbJpZB4KzqhiQ/you-can-t-imitation-learn-how-to-continual-learn) **(March)**
* [**“Podcast: Jeremy Howard is bearish on LLMs”**](https://www.lesswrong.com/posts/hvun2mP2yEr4kyKWk/podcast-jeremy-howard-is-bearish-on-llms) **(March)**
* [**“LLMs are (still) mostly powered by imitative learning, not RL”**](https://www.lesswrong.com/posts/wYpjXRLqbLbnmjbJP/llms-are-still-mostly-powered-by-imitative-learning-not-rl) **(July)**
* [**“Pretraining data, not verifiability, is why LLMs are especially good at math (and coding)”**](https://www.lesswrong.com/posts/xvdngZAqFZfek7KGH/pretraining-data-not-verifiability-is-why-llms-are) **(September)**

![mbrzgovk9pzhviiqphjh.webp](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796390896/lexical_client_uploads/pbqoqbvzbha5eyjenucg.webp)

The theme of some of those posts is that, while LLM reinforcement learning is in the spotlight these days, it’s the tip of an iceberg built on LLM imitative learning (pretraining and supervised fine-tuning).

## 3.5 Fixing up old posts

As usual, I spent a bunch of time this year correcting and refining old posts. (A.k.a. “paying down technical debt”.) One of those sets of revisions was big enough to earn its own announcement post:

* [**“New version of ‘Intro to Brain-Like-AGI Safety’”**](https://www.lesswrong.com/posts/rreDwHXgnhEDKxkro/new-version-of-intro-to-brain-like-agi-safety) **(January)**

(Fun fact: As far as I can tell from googling, that revision [made me](https://www.lesswrong.com/posts/wBHSYwqssBGCnwvHg/intro-to-brain-like-agi-safety-2-learning-from-scratch-in#2_3_3_Learning_from_scratch_is_NOT_the_more_general_notion_of__plasticity_) the first person in history to use the terms “brain plasticity” and “mutable variables” in the same sentence. What the hell, neuroscientists?)

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796395584/lexical_client_uploads/lluxovubxw1r71wryjbs.png)

The January revision of “Intro to Brain-Like-AGI Safety” includes a [rewritten discussion](https://www.lesswrong.com/posts/hE56gYi5d68uux9oM/intro-to-brain-like-agi-safety-3-two-subsystems-learning-and#3_9_Timelines_to_brain_like_AGI_encore__How_should_I_feel_about_a_probabilistic_timeline_) of what I call “the insane bizarro-world reversal of Pascal’s wager”, wherein people talk as if we shouldn’t try to mitigate a possible future catastrophe until we’re >99.9% confident that the catastrophe will definitely happen.

The rest of the corrections and changes were too minor to a warrant a full announcement post, but I listed many of the changes in “shortform” posts: see the ones from [January](https://www.lesswrong.com/posts/btHmC88KCZdzimBCM/steve-byrnes-s-shortform?commentId=8nMkXyYfmR89kN4XJ), [April](https://www.lesswrong.com/posts/btHmC88KCZdzimBCM/steve-byrnes-s-shortform?commentId=Ep4DB5o4aoimEAwQo), [May](https://www.lesswrong.com/posts/btHmC88KCZdzimBCM/steve-byrnes-s-shortform?commentId=GoX25jstgFR3sCiL5), and [June](https://www.lesswrong.com/posts/btHmC88KCZdzimBCM/steve-byrnes-s-shortform?commentId=XFhHsAzfa7To74ySq).

Many of these improvements were related to [@Lucius Bushnaq](https://www.lesswrong.com/users/lblack?mention=user), [@Linda Linsefors](https://www.lesswrong.com/users/linda-linsefors?mention=user), [@philh](https://www.lesswrong.com/users/philh?mention=user), and especially [@rif a. saurous](https://www.lesswrong.com/users/rif-a-saurous?mention=user) spending god knows how much time scrutinizing my writing and then reaching out to me with long lists of difficult questions. Many thanks to them!!!

I also put my 2024 post [“Neuroscience of human social instincts: a sketch”](https://www.lesswrong.com/posts/kYvbHCDeMTCTE9TAj/neuroscience-of-human-social-instincts-a-sketch) onto a preprint server for easier citing and printing: <https://doi.org/10.5281/zenodo.17953592>. Thanks Ash Dorsey for helping with the PDF conversion.

## 3.6 Outreach part 1: for people who don’t get why AGI and ASI is a big deal

Per [Yudkowsky 2013](https://www.lesswrong.com/posts/ZiRKzx3yv7NyA5rjF/the-robots-ai-and-unemployment-anti-faq):

> Asking about the effect of machine superintelligence on the conventional human labor market is like asking how US-Chinese trade patterns would be affected by the Moon crashing into the Earth. There would indeed be effects, but you'd be missing the point.

This is a very important intuition to get across, and for years I’ve been trying to explain it in different ways to different types of skeptical audiences. I have four new entries in this genre in 2026:

* [**“Are there lessons from high-reliability engineering for AGI safety?”**](https://www.lesswrong.com/posts/hiiguxJ2EtfSzAevj/are-there-lessons-from-high-reliability-engineering-for-agi) **(February)**

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796396048/lexical_client_uploads/ap42cim1bfocpfwt80ja.png)

In [“Are there lessons from high-reliability engineering for AGI safety?”](https://www.lesswrong.com/posts/hiiguxJ2EtfSzAevj/are-there-lessons-from-high-reliability-engineering-for-agi), I talk about how things like the Parker Solar Probe are designed and built, and whether we can use similar procedures for de-risking powerful AGI. (Spoiler: No we can’t, at least not without radical new technical alignment ideas. And even if it were possible, I sure don’t trust or expect AI companies to do so.)

* [**“The brain is a machine that runs an algorithm”**](https://www.lesswrong.com/posts/eKGjwRSQD3BLxmBcu/the-brain-is-a-machine-that-runs-an-algorithm) **(February)**

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796396492/lexical_client_uploads/ed2fbyh8wnfkx7h5gn3g.png)

An extraordinary amount of ink has been spilled from a simple confusion between the technical jargon definition of “computer” (which could be clockwork, electronic, hydraulic, etc.), and the colloquial definition of “computer” (= “electronic programmable computer” in the technical jargon). To avoid this confusion, I just say [“The brain is a machine that runs an algorithm”](https://www.lesswrong.com/posts/eKGjwRSQD3BLxmBcu/the-brain-is-a-machine-that-runs-an-algorithm).

* [**“What do I mean by ‘Artificial General Intelligence’?”**](https://www.lesswrong.com/posts/nQH2GhkmSmHoCAN8R/what-do-i-mean-by-artificial-general-intelligence) **(July)**

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/71d6c25042993875a27c68d6619fe047836230116e9d3f02cfb8b416a9bc753d/k2zzwt1bdcsl0rzrqh3i)

Don’ t be put off by sci-fi! Every technology was sci-fi before it was invented. From [What do I mean by “Artificial General Intelligence”?](https://www.lesswrong.com/posts/nQH2GhkmSmHoCAN8R/what-do-i-mean-by-artificial-general-intelligence)

* [**“Will almost all future companies eventually be founded and run by autonomous AIs?”**](https://www.lesswrong.com/posts/BHEcssYwYrzTBf9Qm/will-almost-all-future-companies-eventually-be-founded-and) **(July)**

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796395876/lexical_client_uploads/ncbhotwohth3utantdw0.png)

Original source [here](https://x.com/steve47285/status/1744844055631085750). From [“Will almost all future companies eventually be founded and run by autonomous AIs?”](https://www.lesswrong.com/posts/BHEcssYwYrzTBf9Qm/will-almost-all-future-companies-eventually-be-founded-and).

## 3.7 Outreach part 2: Everything else

My work found some new audience when [Adam Marblestone kindly shilled it on the Dwarkesh podcast](https://www.dwarkesh.com/p/adam-marblestone).

[My second appearance on Liron Shapira’s “Doom Debates” podcast](https://lironshapira.substack.com/p/ai-genius-returns-to-warn-of-ruthless) went well, and got [16,000 views on YouTube](https://youtu.be/_ZRUq3VEAc0?si=0hVjV7KsZQuYxwZ9).

The paper “Cellular scaling laws in the mammalian brain” by Fei Chen & Evan Macosko[came out in the journal Cell](https://www.cell.com/cell/fulltext/S0092-8674(26)01017-2). It dovetails with many of the neuroscience ideas I’m always pushing, but put into the context of transcriptomics and psychology. Thanks Fei & Evan for lots of great conversations while they were working on this.

Other odds and ends in the outreach category: I attended a workshop, I attended a conference, I gave talks to a number of audiences, I wrote some spicy tweets, I talked to a bunch of people, etc.

My trips to the Bay Area continue to get weirder each year; this time I had an incident where a robot mysteriously followed me around for five minutes, staring at me; and a surreal conversation where I patiently tried to explain to a powerful AGI research leader why near-term human extinction from AIs would be a bad thing (“OK, next question, suppose your neighbor’s daughter dies in a car crash tomorrow. Are you happy or sad about that?”). I can only imagine what living in the Bay Area full-time must do to people’s sanity, and am delighted that I don’t have to.

## 3.8 Random posts in my free time

Just for fun:

* [**“Some takes on UV & cancer”**](https://www.lesswrong.com/posts/t7GeZngqtzW49HceY/some-takes-on-uv-and-cancer) **(April)**
* [**“Tales of rebellion against externally-opaque meritocracies”**](https://www.lesswrong.com/posts/m8cP9KfkYMMCCQGrb/tales-of-rebellion-against-externally-opaque-meritocracies) **(August)**

# 4. Plan for 2027

My plan for 2027 is the same as my plan for every previous year: solve (or make progress towards solving) the technical alignment problem for brain-like AGI, or prove (or make progress towards proving) that no solution exists.

This would include pseudocode for reward functions and training environments, and sorting out which aspects can be tested and de-risked in advance and how, and making a plan that fits into a sensible and ethical larger strategic picture, and so on.

The immediate next steps is to sort out the neuroscience and psychology stuff mentioned in §3.2 above, related to how people wind up with certain types of goals that lack straightforward social explanations. I also think I need a broader understanding of how personality connects to neuroscience. My forthcoming posts are a little piece of that.

In addition to that main project, I plan to continue opportunistically dabbling in other aspects of AGI safety, neuroscience, outreach, and so on, as I have in the past.

If someone thinks that I should be spending my time differently in 2027, please reach out and make your case!

# 5. Acknowledgements

Thanks Jed McCaleb & [Astera Institute](https://astera.org/) for generously supporting my research since August 2022!

Thanks to all the people who comment on my posts before or after publication, or share ideas and feedback with me through email or [other channels](https://sjbyrnes.com/), and especially those who patiently stick it out with me through long back-and-forths to hash out disagreements and confusions. I’ve learned so much that way![[2]](https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans#fnlaou1c8h5zf)

Thanks Lightcone Infrastructure ([don’t forget to donate](https://www.every.org/lightcone-infrastructure/f/2026-fundraiser)!) for maintaining and continuously improving this site, which has always been an essential part of my workflow. Thanks to everyone else fighting for Safe and Beneficial AGI, and thanks to my family, and thanks to you all for reading! Happy Holidays!

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796356221/lexical_client_uploads/zmwil6k3qrjjcihwictw.png)

Celebrate the holidays with the *good* kind of “high P(doom)”!

1. **[^](https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans#fnref3caylgi7j1w)**

   Parts of this ancient lore have been climbing back up towards the status of “common knowledge” in the past six months, at least among technical alignment researchers, thanks to the [Hugging Face incident](https://huggingface.wtf/) and similar.
2. **[^](https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans#fnreflaou1c8h5zf)**

   The “MVP Steve helper” award for this year goes to Rif A. Saurous (see §3.5). Honorable mentions include the temporary “Steve Byrnes reading group” consisting of Lucius Bushnaq, Linda Linsefors, and philh (again see §3.5), and [@habryka](https://www.lesswrong.com/users/habryka4?mention=user) for an endless comment thread that led to the post [Some “coherence arguments” are two different things in a trenchcoat](https://www.lesswrong.com/posts/5a4tuSNDNodPsiS26/some-coherence-arguments-are-two-different-things-in-a). Thanks to many others as well—see acknowledgments at the bottom of any post I wrote this past year.

  
  
[Discuss](https://www.alignmentforum.org/posts/HSHzrZgTK7DC3YHeG/my-agi-safety-research-2026-review-27-plans#comments)
