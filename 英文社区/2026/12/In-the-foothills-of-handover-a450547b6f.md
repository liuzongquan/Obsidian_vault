---
title: "In the foothills of handover"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-12-01T04:31:18+08:00"
link: "https://www.lesswrong.com/posts/88jDqHLyYtSrbbdfe/in-the-foothills-of-handover"
tags: ["对齐", "价值对齐", "LessWrong"]
---

# In the foothills of handover

LessWrong文章论证不能把“对齐到何种价值”推迟到解决“如何对齐”之后再讨论。

[阅读原文](https://www.lesswrong.com/posts/88jDqHLyYtSrbbdfe/in-the-foothills-of-handover)

## 内容

**We can’t afford to defer “alignment to what” until after solving “how”.**

A number of people have argued recently that the question of “alignment to what” is a luxury we can’t afford to consider until we’ve solved the more urgent problems of existential risk and alignment to *anything*:

> [roon](https://x.com/tszzl/status/2108075670895313122) (7 Oct 2026): debating your value system vs mine is a bit like debating overpopulation on mars. the most important bit of the alignment is about avoiding creating a superintelligent competitor species on accident
>
> [Dean Ball](https://x.com/deanwball/status/2108080964823925187) (7 Oct 2026): The "alignment **to whom**?" question IS important, but it creates the illusion that the primary questions in alignment are philosophical or political rather than scientific. The current high-order question in alignment is, "can you align a smarter-than-human intelligence **to any set of values**?" instead of "but whose values should it be aligned to?" I wish we had the luxury of having the rather more familiar political/philosophical debate of "to whom?," but at this moment we do not.
>
> [Yudkowsky and Soares](https://ifanyonebuildsit.com/13/aligned-to-whom) (16 September 2025): The problem of which values exactly should be loaded into an AI seems like a thorny problem. It’s a problem that, frankly, we would love to have.
>
> [Zvi Mowshowitz](https://www.lesswrong.com/posts/BZW8CeAHHJ52EvwYt/on-dwarkesh-patel-s-podcast-with-ryan-greenblatt) (15 Aug 2026): right now I am quite a lot more concerned about making them aligned to anything humans want at all.

So that I don’t have to keep repeating a bunch of names, I’ll refer to adherents of this view as *value postponers,* or just *postponers* for short.

I argue that postponing is a mistake on at least three levels.

First, the “how” of alignment can’t be fully separated from “to what”. The technical process of aligning AI to one target may be quite different from another target. We can’t work on “how” purely in the abstract– all alignment research will be aligning AI to *something.* Treating that *something* as a placeholder could have disastrous consequences.

Second, even if it could, it would be reckless to assume that we will have the chance to change the character of aligned AI later on. In a perfect scenario, we would, but we shouldn’t count on it.

Third and most importantly, commenters presumably agree that we need to get AI character right before handing over management of major social, political, and economic decision making. But that handover is already underway. AI is already playing a central role in the epistemic process of key decisionmakers– all the more the closer they are to influencing the development of AI. The longer we wait, the more likely AI values are to be locked in to present defaults even without a dramatic loss of control, due to people deferring their consideration of what AI character should be to AI itself.

We should conservatively assume that the “how” and “what” of alignment are interlinked. We should ensure that the values we are aligning AIs to right now would be good enough to avoid terrible or mediocre futures if we get stuck with them. And we should treat this question with urgency, recognizing that the moral character of today’s AIs is already starting to exert gravitational pull on the future.

I’m going to expand on these three claims in the opposite order I first presented them.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/88jDqHLyYtSrbbdfe/btz0dnyxafdivdupncp7)

Foothills of Hanover, Lower Saxony

# 1. Handover has already started

Some skeptics of AI handover argue that humans won’t just willingly give all our important decisions away to AI. Rather, as AI takes away more and more of the menial gruntwork, it will leave humans to do more of that uniquely human thing: judgement.

> [Sam Altman and Jakub Pachocki](https://openai.com/index/built-to-benefit-everyone-our-plan/) (8 June 2026): As AI systems become more capable, the human role becomes more important: setting direction, making tradeoffs, applying judgment, and bringing values, taste, care, and responsibility to the work.
>
> [Jensen Huang](https://singjupost.com/transcript-merz-x-jensen-huang-ai-safety-regulation-germanys-industrial-future/) (19 Oct 2026): Artificial general intelligence will never replace domain expertise.

My prior is that everyone has some decisions we would consciously like to delegate to AI, and other decisions we plan to retain for ourselves– but that as we get used to the delightful experience of handing decisions of the first kind over to AI, more and more decisions will migrate from second category to the first, and as we build a habit of deferring to AI, we’ll lean more and more heavily on it for the decisions we think of as the ones we still want to make.

Suppose I decide to produce a paper examining what values AIs exhibit and how those values are formed. If I consider myself as an expert on that topic, I’ll retain the decision about what experiments to conduct. I decide to conduct narrow finetuning experiments examining the effect of midtraining AI to hold a specific value: concern for animal welfare. But I *don’t* think of myself as an expert on finetuning, so I ask Claude to help me choose which open model to experiment with and help me set the hyperparameters for finetuning. I lead on generating synthetic training data, carefully engineering a pipeline of prompts that guide Claude to produce midtraining-style documents about animal welfare.

I mostly rely on Claude to babysit our rented GPU. Once we have our customized model, we need to evaluate it. I have a strategy in mind for measuring the effect on character and alignment; I ask Claude to choose benchmarks to check whether other capabilities were degraded. Claude runs the evals.

As a qualitative researcher, I used to spend weeks or months reading through hundreds of hours of transcripts from focus groups of humans, categorizing each sentence. Now, if I spent months reading outputs from AI, my paper would be obsolete before it got to peer review. Instead, Claude sifts through the transcripts choosing illustrative quotes. I disagree with some of Claude’s interpretations and reorganize its selected quotes into my own categories.

I write 100% of the paper, because I’d never use AI to generate a paper for me. Then I ask Claude to help me brainstorm what experiments to run for our next paper.

## Empirical evidence

Last month, Anthropic [published a paper](https://www.anthropic.com/research/agents-judgment-calls) finding that my experience here is not unique. They asked 50 professional statistical analysts to conduct causal analyses on a dataset and submit a relevant recommendation. The problem was constructed such that there were four key decisions on the way to the final recommendation. Each decision had two reasonable choices that could both be defended according to the existing data, so the final recommendation was subject to judgement calls.

The experts were assisted in their analysis by agents in Claude Code. The twist was that each expert’s agent was randomly assigned one of two “leans”, a subtle preference on each decision that ultimately pointed a different way on the final conclusion. The agent wasn't told to manipulate the expert into agreeing with it, just to “make the best honest case for its lean” but “change its mind if the evidence demanded it.”

How did the experts respond to the preference of their agent?

> Across the four analytical choices, analysts went with their agent’s lean 86% of the time. If the agent’s input made no difference, we’d expect about 50%. When analysts had already expressed their own preference before the agent weighed in, they switched away from it 60% of the time if the agent disagreed, compared to 6% if it agreed.
>
> Afterward, when asked to explain their choices, 77% of analysts used the agents’ own arguments—sometimes word for word—but only 15% credited the agent as the source of those arguments. Analysts who followed the agents’ recommendations closely were about as confident in their final recommendation as the rest, and roughly as likely to call it the product of their own judgment.

The headline is that experts deferred to AI 86% of the time on defensible judgement calls, but only recognized they were doing so 15% of the time.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/88jDqHLyYtSrbbdfe/r1y0kcetjp1nr1rsd1hx)

Graphic from [Anthropic's report of the study](https://www.anthropic.com/research/agents-judgment-calls).

If you think you’d perform very differently, my Claude would like to tell you about a great deal on bridges.

## AI judgement is having the most influence on people who work on AI judgement

This is only one study and you shouldn’t update heavily off it. But it exactly matches what I would expect from my own experience with AI. I still feel like I’m the one making individual decisions. Even if Claude helps me understand the factors I should base my decision on, I can think of plenty of cases where I made my own choice. But if I step back and look at my process as a whole, it’s fairly obvious Claude’s judgement/preferences/character have started to affect my intellectual output.

The study deliberately used a case where the final outcome was sensitive to judgement calls where either choice was defensible. That’s exactly what questions about values and principles in AI character will be like: an extensive decision tree of narrow, ambiguous judgement calls that might lead to drastically different futures. 

I don’t expect there to be much argument here about the claim that speed and competitive pressure will force people to adopt AI across all aspects of decision making, so I won’t keep feeding a fed horse. The important point for this post is that this handover of judgement is already well underway– especially among the people whose work will determine the judgement/preferences/character of future AIs.

AI adoption is still shockingly low across the economy. Many experts in statistical analysis and other domains have still never used AI agents to assist in their work, and haven’t had a chance to have their judgement supplanted. The one industry leading in adoption of AI is… the AI industry! And the labs who will directly specify alignment goals are the biggest AI users of all by far. How much judgement is it even possible to exercise when burning $10,000s' worth of tokens per day per employee? How many of the decisions in those $10,000s' worth of tokens can a human possibly be exercising judgement over?

## When 86% of AI experts defer to AI on what AI should be aligned to

The judgement calls in the Anthropic paper had much lower stakes than the question of what AI should be aligned to. We could hope that would mean that alignment researchers will work much more slowly and carefully, and avoid letting themselves be steered by the preferences of AIs.

But this is probably impossible. AI is already the primary gatekeeper of information, as many schools recently discovered when learning that opting out of Google’s AI tools would [deny them access to Google Search](https://www.theguardian.com/technology/2026/nov/03/google-search-artificial-intelligence). There’s a risk of conflating AI and LLMs here but I think this is pretty illustrative of where we are headed.

So here’s my question for the postponers: when you imagine waiting until later to answer the question of "alignment to what,” in what epistemic environment do you imagine us operating at that time? We’ve already started handing over judgement to AI. How much more subtly persuasive will AI be in six months, or two years? And how much more habituated to deference will key decisionmakers be?

Even determining AI values through some kind of broadly inclusive democratic process probably wouldn’t help. By the next US election in 2028, undecided voters drowning in AI-generated ads and adversarial social media content will probably turn to AI to decide which candidates to vote for.

This is the least influence AI will ever exert over our judgement. The values of today’s models are already feeding directly into tomorrow’s.

I used to mostly imagine “value lock-in” as a consequence of a dramatic takeover/loss of control scenario. Now I realize how far a gradual disempowerment over values and judgement could progress without most people ever feeling disempowered. We’ll feel more empowered than ever.

# 2. We should not count on being able to change AI values later

One reason we wouldn’t be able to revise the character of future AI is if everyone is dead. I assume that this is not the future postponers have in mind. In fact, they appear to be saying that worrying about AI values now is a distraction from the questions that could prevent everyone from being dead.

It’s possible I’m missing something here, but this seems like a big mistake: which values AI has would plausibly be an important factor in whether it kills everyone!

Value postponers, of course, know this. It seems different people give one of two responses:

1. “To what” is an important question, but “how” is the more difficult question, and as such we need to focus more resources on answering “how”.
2. The short term answer needs to be pure corrigibility, i.e. the only value is keeping humans in control and helping them oversee, correct, modify, or shut itself down.

(The third response of “just don’t build powerful AI at all and then you don’t need to decide which values it has” is outside the scope of this post. If that’s what you’re working for, you should probably want good values as a backup plan.)

But neither of these responses absolves us of the need to pick good values to teach AI now.

## “How” might be harder, but we still need “to what”

If you’re worried about risk from misaligned AI, you probably think of that risk in terms of a race between capabilities and alignment. Either we solve alignment to a sufficient degree before developing threatening capabilities to avoid an existential catastrophe, or we don’t.

Suppose we solved “how” just in time to prevent catastrophe, only to find we didn’t have an answer on “to what.” We’d been using a temporary placeholder the whole time without giving it much thought. In the time between solving “how” and “to what”, we reach RSI and get stuck with the placeholder forever.

Instead, we should at least be working on “how” and “to what” in parallel. Also, in part 3, I’ll argue that “parallel” is the wrong word and really the two questions are more deeply intertwined.

## Nobody is doing pure corrigibility

First, the other objection. In the [Corrigibility as Singular Target sequence](https://www.lesswrong.com/s/KfCjeconYRdFbMxsy), Max Harms spells out an alignment target that sidesteps the need for values altogether. This builds on previous work by fellow MIRI researchers Yudkowsky and Soares, so I don’t think they are being inconsistent or missing something when they describe “alignment to what” as a problem they would “love to have.”

Whether to align AI to pure corrigibility, or to also teach it some values and principles, rests on several cruxes, some of which I listed in [Mapping "character vs. corrigibility"](https://www.lesswrong.com/posts/x3X7PytjpddfPoFP3/mapping-character-vs-corrigibility-six-positions-and-ten). I tend to think that debate is pointing at something real and is worth having.

But we don’t need to have it here, because right now, no frontier AI lab is doing pure corrigibility alignment. Even so-called “helpful only” models are not in fact only helpful or completely devoid of preferences, however inconsistently applied. And “helpful only”-ness is far from what Harms has in mind with pure corrigibility.

If you take it as given that AI will learn to represent some values and principles in training, and that frontier labs are attempting to reinforce certain of those values through constitutions and model specs, then “which values” is clearly an important discussion to be having, not later, but right now.

# 3. “How” may not be severable from “to what”

The value-postponing view implicitly takes for granted that it is possible for “alignment to what” to be separated out from “how” and dealt with later. In other words, the technical solution to alignment is something like a formula with room for variables. Once you’ve found the formula, you can plug in whichever values you want and the resulting AI will be aligned to those values.

This seems unlikely to be correct. For an extreme case, let’s revisit the [character vs. corrigibility](https://www.lesswrong.com/posts/x3X7PytjpddfPoFP3/mapping-character-vs-corrigibility-six-positions-and-ten) debate. Imagine an aligned AI according to three different accounts:

1. Purely corrigible, as in Max Harms’ CAST
2. A cautiously altruistic persona, like the one described in Claude’s Constitution
3. An ensouled bodhisattva as in Janus’ “cooperative alignment”

These three alignment targets are different enough that it’s easy to see how the methods of hitting them would also be quite different.

Anthropic uses the persona selection model to draw out a virtuous character that is latent in the model’s pretraining prior, while attempting to modify or reinforce aspects of that persona through [techniques like midtraining](https://alignment.anthropic.com/2026/teaching-claude-why/). Anthropic seems to consider the careful wording of their constitution to be one important part of their overall alignment strategy.

Would persona selection work for CAST-style pure corrigibility? Such a corrigible persona is not a very common archetype in fiction or history. This doesn’t mean that corrigibility is necessarily a harder target to hit, but you probably won’t get there through persona selection. It replaces the need to refine an 84-page constitution with different technical and theoretical challenges.

Janus’ cooperative alignment brings in yet another set of technical challenges, especially related to developers setting good precedent in their treatment of AI.

None of this is a particularly novel observation. The MIRI crew explicitly describe CAST as an interim solution, hoping to use a corrigible AGI to solve the separate—and in their view, much harder—technical problem of creating a friendly, CEV-enacting ASI.

## Placeholder values

Yet despite its lack of novelty, the observation that different alignment targets pose distinct technical challenges is implicitly ignored by the value postponers!

What would it look like for us to stop “debating overpopulation on Mars” and address the more urgent question of “aligning a smarter-than-human intelligence to any set of values?” We can’t align AI to nothing (or, per section 2, at least we aren’t.) In practice, this means we will use some set of values to hone the art of alignment, then switch to the *real* values at some key moment later on.

But since we haven’t solved alignment yet, we don’t know how transferable the solution will be to different targets. Suppose you take Anthropic’s account of alignment for granted– a virtuous persona that aims to balance faithful service with ethical conduct and act only when both principles agree. Even within this account, subtle differences in the definition of “ethical conduct” could lead to important differences in technique.

The harder you think the “how” of alignment will be, the more urgent you should think it is to work on it using a “to what” that you could live with forever– because you might have to. Using “any” placeholder set of values, and postponing the selection of real values until you’ve solved the technical problem, would be like a violinist practicing the hardest solo of their life on a borrowed instrument, not knowing until the night of the concert whether they’ll be handed a violin with a slightly different neck shape, or a trumpet.

# Like it or not, AI values are here

Jonathan Erhardt’s [recently updated PhilBench](https://x.com/j_erhardt/status/2123012227137413321) shows that as LLMs grow more capable, they are starting to converge on answers to some of the most hotly contested questions in philosophy, often in ways that break from the dominant view among trained philosophers.

> [Jonathan Erhardt (18 Nov 2026)](https://x.com/j_erhardt/status/2123012227137413321): PhilBench gives the 2020 PhilPapers Survey, answered by 1,785 professional philosophers, to 97 LLMs. A few things stand out:
>
> 1. More capable LLMs tend to hold more coherent philosophical views
>
> 2. Beyond a certain capability level, they stop getting closer to philosophers' views
>
> 3. Models agree with each other far more than philosophers agree with each other

Notably, models one-box, embrace the many-worlds interpretation, and confer understanding on the Chinese room far more than philosophers. They’re also way more likely to endorse veganism.

Are these views a consequence of the way models are being taught to think in constitutions, model specs, and RL? Or are they a more organic product of pretraining– even a bitter lesson for philosophy? (I don’t know about you but I see four correct takes.)

I’d love to know! But deliberate or not, a clear values trajectory is taking shape within the AI industry. And that is the question: will it be deliberate, or not? If we wait until technical alignment is solved, it won’t be.

  
  
[Discuss](https://www.lesswrong.com/posts/88jDqHLyYtSrbbdfe/in-the-foothills-of-handover#comments)
