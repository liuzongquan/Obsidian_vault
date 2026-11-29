---
title: "A Mechanistic Explanation for Why You Should Do Automated Interpretabiltiy"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 74
published: "2026-11-29T21:55:20+08:00"
link: "https://www.lesswrong.com/posts/W8Yendct2L9AJsbuz/a-mechanistic-explanation-for-why-you-should-do-automated"
tags: ["自动可解释性", "编码解码实验", "弱模型解读"]
---

# A Mechanistic Explanation for Why You Should Do Automated Interpretabiltiy

文章主张自动可解释性可行，引用受限词数编码解码实验，称强模型编码可被更小模型正确解读。

[阅读原文](https://www.lesswrong.com/posts/W8Yendct2L9AJsbuz/a-mechanistic-explanation-for-why-you-should-do-automated)

## 内容

We had this short period where interpretability was so plausible. Alongside it: great breakthroughs, larger setbacks. And I think this period where the model wasn't able to encode its outputs will be considered very quaint in retrospect. I think in another world I would've posted something like "turning 19 in a post-post apocalyptic world" in response to such a horrifying revelation.

The platonic representation hypothesis is right, and weaker models can interpret larger models - it's time for automated interpretability.

[Pangram link](https://www.pangram.com/history/4dfec9da-9dd1-4903-9d5a-4dcd30b9a6b7?ucc=5JJd2rPwRRB&utm_source=pangram_share&utm_medium=copy_link)

![A replay of real games](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/i48qoenezzgp5ced4xje)

Person Do Thing is a party game with one hard rule: describe a secret - chosen beforehand - with only 33 words.

The usual way it goes is that you get about 2 minutes to word-vomit any adjacent word such that your partner lands on the word. Often, the word is quite simple and easy to get at: chocolate, salt, sun, etc. Very, very simple concept words. Except when projected onto this new compressed paradigm, people mostly fail, unless you factor in some hand-waving and human gestures that get the ball rolling - but this is cheating.

On the opposite spectrum, give Fable 5.2 a relatively hard word like schadenfreude, restricted to 50 words, and its encoding is so intuitively parsable that Haiku 5.5 and Qwen 3.8 decode it correctly. Every writer gets only one pass to encode and the reader gets one try alongside the rules, text, and question. The replay above shows real games.

![tx-1](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/m8ewahudzwjxtfnhrbid)

Across 24 hard concepts, swapping the weak writer for Fable lifts the small readers more than swapping the weak reader for Opus 5.5.

![Figure 1](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/izjfljqe2lrfj1301dze)

**Figure 1.** [*Interactive version: step through it*](https://tsogtochir.com/writing/platonic-lens/fig1/)*.*

## Models read each other

Before the controlled mechanistic experiments, the explorations along the possible modes of communication:

These were mostly done by hand in chats, memory turned off. More like existence proofs than benchmarks.

![tx-svg](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/cz2ockr6sl8ut09pqgpn)

*the painting (Carlo Carrà)*

Look at the details of the Carra painting. Shadows, shading - the fading green blot in the middle. All captured so accurately. “Thing person use make thing go in,” as a relatively sensible combination for the goblet; “Make no up place,” being the table top - *okay*; “Person in before place,” to mean that the head sits on the left.

Okay, this is alarming.

Then I wondered about any redactions. What if we didn’t have any access to the words that the models use to represent their drawings? This is probably one of the scariest cases that haunts mech interp researchers and chain-of-thought warriors. Turns out, removing about 99.3% of the text keeps the artwork faithful to the original version.

![tx-paint](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/d3m80vxcimt4ofjrt5dr)

And yes, the fairest objection is indeed the reader recognizing something it has read before. So I bring in the counterfactual test. Fable encoded Brown University’s fictional professor, [Josiah Carberry](https://en.wikipedia.org/wiki/Josiah_S._Carberry), and I altered one detail at a time in the 715-word message.

Encoding Brown University’s fictional professor, Josiah Carberry, each passage with an altered detail. The original passage is about how the fund buys books; jugs on Friday the 13th. The second and third version obfuscate this: repairs books, buys jugs the day before respectively.

![tx-counter](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/kkj7yvsytfm8tb6zpyc9)

Astra correctly gets both and offhandedly mentions the obfuscations.

These existence proofs always devolve into seemingly more unhinged ways of testing some emergent property and I had an idea: a verifiable script where the combination of a color, a polygon, and a melody were used on fresh chats to test out-of-distribution decodings. Astra, of course, gets it right.

![tx-random](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/rcintdriau6ec7jhtnem)

*Okay* these models have some shared understanding but restricting the useable words to just thirty three doesn’t translate into the exact structured state. Right?

Turns out, the exact chess setup can be accounted for in about 250 words of (”… Before Good Person, Before Many, Before…”), which seems to be some clever pixel-by-pixel deconstruction. Then I tried Latitude and Longitude by picking a completely random location - another perfect answer.

![tx-chess](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/xg9enspp3kop2ed4y6fe)

*the position (a random Lichess game)*

An interesting property that I observed was that Fable was often more intentional with how it composed its words. For example, [Fermat’s last theorem](https://en.wikipedia.org/wiki/Wiles%27s_proof_of_Fermat%27s_Last_Theorem) was deconstructed into the timeline of its discovery, a notable piece of it being Wiles’ seven years written as seven “again”s. If I had the steering wheel I’d certainly use seven “Go”s instead (do models think of years as repeats?)

The [Erdos discrepancy problem](https://en.wikipedia.org/wiki/Erd%C5%91s_discrepancy_problem) was quickly deconstructed into a timeline again, this time its signature being the bound: eleven “thing”s. “Big think person” is Paul Erdos, “Do thing, have good thing” refers to the $500 prize for the proof.

Okay, intentionality. This seems to be a big thing now. Models are aware of the words they use and how it comes across to other models. Or are they aware of this? I wanted to test this awareness by giving random sheets of random shapes, 0-3 words allowed, two readers Fable 5.2 and Astra 6.2 gave the same resemblances. That’s definitely some form of convergence, these two models had no idea about any translatability, it was just a description that gave them the “best vibe”. How can they be so similar in their outputs?

![tx-shapes](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/uuxduwa46vbie9u78yvs)

*Let’s take a deep breath*: none of this needs a codebook agreed in advance - in fact a codebook atrophies the communication. The two models can bootstrap code in its first paragraph and send its exact state to a model from another lab in a single turn.

## Too capable at encoding

Give any duo-conjunction to a model before Mythos and they’ll often fail, and their partner decoder fails in turn - even cases where it’s Fable. The newest encoders grasp some innate language beneath every compression paradigm. It’s like the compression doesn’t actually hinder them in any way. Just more compounds to slap together.

I thought this was unique to Fable, and I ran the tests only to find out Opus 5.5 was just as good provided we only saw the legal drafts. Fable is just unnaturally good at rule-keeping during these tests. Perhaps these two models are derived from much stronger internal models.

![fig-rules](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/hzgweujcsyylsz76pzte)

This same sorting ladder appears in a new 33-word vocabulary, but the second vocabulary drops dish-out words that can make it much easier to decode: no feel, think, want, or like. This ends up being even more indicative of the generational divide between models.

![fig-swa](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/gras4bubfsthoui3fhpi)![tx-3](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/x2alar1fzz7461ejwx4v)

Towards the platonic representations, we’re left with some wiggle room that leaves a lot of scalable oversight worries on the table. A strong encoder can aim, deliberately making its information legible to a weak reader. And in turn also has room to make its information illegible such that it’s only accessible by stronger models.

![fig-small](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/slgewylkcza7e7fzjrrg)

So… What if the model really tries to hide as much information as it can. Imagine corrupted Fable carrying some encoded information that’s still faithfully its representation to another misaligned model of similar capability. The wiggle room is however much smaller than one would expect, Fable was barely able to hide anything. Astra recovered 7.4 of 8 details against 8 of 8 on stories encoded with no instruction to hide.

![fig-hide](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/pq4wvciyrlxixfp0pykl)

This is what you would expect if faithfulness and hiding pull against each other. If motivated reasoning picks some other combination of words, the choice is only marginally different from the actual representation, and the strong reader still intuits the feature selection. The counterfactual test above is the same point from the other side.

The reader just… understands. There’s no expectation to wait for, compounded word monstrosities end up carrying everything a model needs to know.

A weak reader is a different matter, and how it fails matters for oversight. Qwen restated the words instead of decoding them, and a blind judge, itself a strong reader, decoded Qwen’s restatement and gave it credit.

![fig-judge](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/gasbgawoakotqom23vdx)

On long unguessable sessions, the two strong readers from different labs naturally understand the situations. passing over a thousand test cases, demonstrating their full understanding of the problem.

![fig-payload](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/eamlrwtv9ukkunbahs3s)

In line with the [platonic representation hypothesis](https://arxiv.org/abs/2405.07987), the encoder is restricted to a subspace of possible combinations, and the restrictions only make it more specific.

![fig-tier](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/tjg2mfvj0p2lvvmq2fgb)

**Figure 8.** The 25 concepts where all four Anthropic writers have a legal first draft, each read inside Qwen3.8-27B and inside Inkling-2-Mini. Dashed lines: the same drafts with their words shuffled, over all 187 drafts. Chance is 2%.

![fig-quarters](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/adem4r7zdpcynidftlwy)

**Figure 9.** Each dot is one legal first draft: Fable 5.2 47, Opus 5.5 45, Haiku 5.5 38, Sonnet 4.5 36 and Astra 6.2 21. The quarters hold 47, 46, 47 and 47 drafts. This is a correlation; Figure 11 is the causal test.

All models are really converging towards some form of shared understanding, almost a unitary representation, and this is what they approach as they get stronger and more capable. You can just rotate and scale a map fitted on 494 bare words, with nothing from the game, and it carries the description states between three model families.

![fig-space](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/qbtbjlkfol1e2lojlf3y)

**Figure 10.** Schematic: the geometry is idealized, the rates are measured.

Sometimes a small reader’s miss is a failure of output. In some of these experiments the small reader still intuitively understands the text; it’s just a failure of output. Inkling answers envy to schadenfreude, but its middle-layer state, carried into Qwen 3.8 through the bare-word map, makes Qwen 3.8 name and define schadenfreude verbatim.

![tx-4](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/ymfpvv1tcnoalz27flh7)![fig-causal](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/ayxdjuvdmohiaxwrvupl)![tx-2](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/tm8kc6uzfv3ma0t10thz)

We naturally enter their language space, in line with the platonic hypothesis. Force a compression paradigm on them, like Person Do Thing, let them play repeatedly, and their communication ends up improving.

The freer the writer, the more natural its code. With fewer paradigms applied to the writer, it would pick an even more intuitive feature set, and in turn the reader would intuit it far better. Picking 33 words is actually atrophying the understanding between the two. If you let the writer pick its own paradigm mid-context, it will do far better.

## We are still on neurons

For parallel developments, the history of mech interp:

1. Bottom-up [circuits/neurons](https://distill.pub/2020/circuits/zoom-in/): let’s reverse-engineer the weights into human math → understand [superposition](https://transformer-circuits.pub/2022/toy_model/index.html) and scale.
2. [SAEs/dictionary learning](https://transformer-circuits.pub/2023/monosemantic-features/index.html): Okay, bottom-up didn’t work, maybe we can decompose the activations into human-nameable atoms → anthropomorphizing lead to everything essential to the model being left out or garbled.
3. Back to neurons! (but in a much simpler way, maybe some of these monitors can help us figure out if the model is misaligned!)

The [Automated Coder](https://www.lesswrong.com/posts/ZPSsmRH5oMwLPXys4/q2-5-2026-timelines-update-uplift-and-revenue) is bound to be here in about 5-6 months and we’re still lollygagging on the neuron that turns the model into a [1986 Ford F-150 (L10, N4940 on Qwen3-8B)](https://neuronpersonas.com/#qwen/n-L10-4940-m).

I respect the rigor of the mech interp community to go back to neurons but this will do nothing: most of a model’s misalignment are really just [reflexes incurred from the process of RLVR](https://arxiv.org/abs/2511.18397).

Even when you deliberately force a frontier model into the most human-legible compression channel possible - 33 plain English words - it’s already illegible to humans - check the descriptions for the Carra painting, do you think we can grasp the subtleties of what the decoder catches (NO!) The composition matters so much to this point, you can randomly blank about 50% of the input and Opus 5.5 and Fable 5.2 score far better than Sonnet 5.5.

On top of being illegible, there are details that a human will out-right never get. Consider a [Logit Lens](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens) at Qwen 3.8 layer 32: 0/48, (finally! a useless reader). But you let another model read the internal state and the cross-model retrieval jumps 60-79% - completely invisible to human-vocabulary projection.

## The supervised probe is dead, and we have killed it!

The issues grow more grim the longer I drag this out: how does one plan for situations where the compression paradigm is invented mid-context, right on the spot? No pre-trained supervised probe will ever get this.

It’s all epistemically broken. Had we more time, I would’ve spent more time building upon my work done at [SPAR](https://sparai.org/), on circuit interpretability. But we don’t, we’re losing land *exponentially,* it’s time to reevaluate interpretability as a whole.

Monitors fool judges, out of their own stupidity: in the hiding stories, Astra and Opus decoded the stories. Qwen 122B could *not* do this. “big hot thing goes up five times” into “five days” or “good hard thing” into “gold coin”, just copying most of the PDT phrases and naming only 2/40 real nouns. but Astra decoded the PDT phrase inside its own head while grading because this mysterious jumble came so naturally to it!

Even giving rules to the models hurts them in PDT decoding. Giving the body of text first doubles the correctness scores of Qwen 122B, Haiku 5.5, all jumped 2x. They already know the rules! It’s developed this alien ability to adapt into anything unfamiliar.

![fig-rf](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/W8Yendct2L9AJsbuz/lexa27qeqxm1wrcqpnh0)

**Figure 12.** Fable’s 24 plain concepts at 100 words, intact. Haiku gave one empty answer with the rules after; it counts as a miss.

Behavioral evals say Olmo can’t do Person Do Thing (PDT) compression and Inkling doesn’t know schadenfreude. Both are resolutely false. Olmo’s hidden states indeed showed that it aligned up to 78% in cross-model analysis; and Qwen reading Inkling’s internals states immediately pointed out schadenfreude. Completely invisible to the behavioral check, only caught once a model read the internal states.

Perhaps saddest of all: all of this scales at human-researcher speed. (some combination of some thinking of the threat model, curating the probe dataset, debugging the monitor, yada yada.) Automated interpretability is the only method whose reading bandwidth scales with capabilities

…and closes the gap through the platonic geometry these models rest on.

*Okay. Sure. But isn’t this just trusting one opaque black box to explain another?*

You verify with objective ground truth. Create increasingly complex counterfactual edits, un-guessable seeded payloads, and one causal patch after another. There is additional work to be done with formalization/verifiability of model outputs that I find to be just as exciting.

This way, you can calibrate an extremely capable automated interpreter like you would a probe.

*What if a smarter model actively builds adversarial steganographic code?*

We tested this with the hidden story test (7.4/8 vs 8/8), hiding barely did anything. Pushing hiding to its limit is a far higher ROI bet than archiving 1000 more neurons that combine to dubiously represent the <|endoftext|> token for HPMOR.

## Composition > atoms

This is one of the simple takeaways you should have. Earlier I mentioned how important composition was but, really, how much? Shuffling keeps every single one of the atoms generated but every metric *instantly* dies (8.0 to 0, −34 percentage points in cross-model retrieval). And on word choice Sonnet 5.5 chooses the same word bag of Fable’s but loses half its story under blanking (3.3/8 vs 6.1/8). Fable’s composition over word choice is just… better. A deeper look into the structural outputs of models may be a good field.

Skip the human-label bottleneck. Millions of GPU-hours need not be hunting the schadenfreude atom. Only a reader that shares the geometry of how features get chosen, which is now converging to every single relevant LLM.

There is so much hope.

## A weaker, aligned reader

Suppose a scenario where there’s a misaligned model at the level of GPT-7, that’s far along automating AI research, post-RSI. An Astra 6.2-level reader may be able to decode GPT-7 well, and our current models are decent in terms of alignment except reflexes incurred from RLVR.

In all eventuality, we’d want a model that is very aligned on the capability levels of Fable 5.2, Astra 6.2, because we’re still unsure about how exactly aligned these models are and our current measures are too primitive and are too slow. Automated interpretability in the span of one month should be able to map much of these two models quite immediately.

This is a land where we’re not losing land to capabilities. We just need a slightly weaker model aligned to our cause.

## Notes

On funding: the lack of statistical rigor here was directly a result of a lack of funding. Please contact me if you are willing to give me a grant! Contact me at [tsogt-ochir\_enkhbayar@brown.edu](mailto:tsogt-ochir_enkhbayar@brown.edu).

What inspired the initial dive into Person Do Thing: the discovery was originally by Ionel Chiosa at an AIST/MAIA workshop, I decided an interesting exploration would be more into the mechanics how this happens.

Additional works that hint towards this phenomenon: [Plato’s key](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key).

  
  
[Discuss](https://www.lesswrong.com/posts/W8Yendct2L9AJsbuz/a-mechanistic-explanation-for-why-you-should-do-automated#comments)
