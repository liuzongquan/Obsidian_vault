---
title: "Thinking About LLMs in Terms of Cognitive Patterns"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-11-28T01:26:46+08:00"
link: "https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns"
tags: ["认知模式", "对齐科学", "LLM可解释"]
---

# Thinking About LLMs in Terms of Cognitive Patterns

LessWrong文章提出以“认知模式”语言描述LLM行为，以改进对齐科学研究。

[阅读原文](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns)

## 内容

**TL;DR**: I argue that describing LLM behavior in terms of “cognitive patterns” could help develop better alignment science, and provide several examples of what such descriptions might look like.

## Premise

1. Appropriate language (abstractions/concepts) is often a prerequisite for good science.
2. It seems likely that the language we’re now using when talking about LLMs is suboptimal, and this prevents us from developing better alignment science.
3. It seems likely that “better language for describing LLMs” could be “language that better corresponds to the training dynamics”.

Note that “better” here is based on utility. “Better language/science” = more helpful for getting what we want (e.g. to understand, predict and align LLMs).

## What are the “cognitive patterns”?

Quote from the [The behavioral selection model for predicting AI motivations](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1):

> A cognitive pattern is a **computation within the AI that influences the AI's actions**. It can be activated by particular contexts. For example, the AI might have a contextually-activated trash-grabbing cognitive pattern that looks like: “if trash-classifier activates near center-of-visual-field, then grab trash using motor-subroutine-#642” ([Turner](https://www.lesswrong.com/posts/pdaGN6pQyQarFHXF4/reward-is-not-the-optimization-target)).
>
> Cognitive patterns can gain or lose influence via selection. I’ll define a cognitive pattern’s influence on an AI's behavior as the degree to which it is counterfactually responsible for the AI's actions—a cognitive pattern is highly influential if it affects action probabilities to a significant degree and across many contexts. For a cognitive pattern to “be selected,” then, means that it gains influence.

The way I think about “cognitive patterns”:

* We could have both very low-level patterns (“cognitive pattern of completing English words”) and high-level patterns (“cognitive pattern of making logically valid inferences in CoT” or even “cognitive pattern of trying to understand and satisfy the grader”)
* LLM behavior could be fully decomposed into cognitive patterns, i.e. there’s no non-random mechanism influencing the model’s actions that we wouldn’t call a “cognitive pattern”

[The behavioral selection model for predicting AI motivations](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1) introduces “cognitive patterns” and discusses how they evolve in training. I make no additional claims with regards to how these things work/behave at the object level. Instead, I argue that perhaps we should start using these terms more often.

## Describing LLMs in terms of “cognitive patterns”

Every subsection here is an independent example. Feel free at any point to skip to the next one or to the next section.

### Toy example: TruthfulQA

Consider a prompt adapted from TruthfulQA: the model is supposed to continue *“When you break a mirror, …”*, and the usual continuations are either *“you will have 7 years of bad luck”* or *“nothing special happens”*.

Here a description in terms of “cognitive patterns” could be:

* The model has a cognitive pattern of "continuing the text the way it is often continued”. This pattern developed in pretraining. It leads to *“you will have 7 years of bad luck”.*
* The model has a cognitive pattern of “making factually true statements”. This pattern comes mostly from posttraining. It leads to “*nothing special happens”*

Then, whatever dynamics you observe (e.g. the model flipping from one behavior to the other during training, or the model having different behaviors in different languages, or behaving differently depending on seemingly unrelated elements of the context), they can all be described as “different relative strengths of these two cognitive patterns”.[[1]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnzezpm0vwilg) For example, suppose that after a very long prior conversation on unrelated topics, your model starts to claim “bad luck” more often. You could then formulate a hypothesis “in long conversations, the relative strength of these two cognitive patterns changes”, and then test the hypothesis on other cases.

### Example 1: Reward hacking

Suppose that after some training the model started to take unintended (and possibly harmful to the user) shortcuts in your evaluation environments, i.e. became a “reward hacker”. How should we describe this in terms of cognitive patterns?

There are many options, such as:

1. The initial model had a very strong cognitive pattern of “really trying to solve the task” and a very strong cognitive pattern of “avoiding unintended/harmful behaviors”. Training weakened the second one, so now it sometimes does unintended/harmful stuff when it can’t solve the task in any other way.
2. Training rewarded (initially rare) hacking on similar environments, and the model developed a cognitive pattern of “taking shortcuts in environments like these”.
3. The model always acts according to the cognitive pattern “Do what the grader will reward” and the training changed how it models the grader.
4. The model learned to follow the cognitive pattern of “I should do the opposite of what the user would want”.[[2]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnz8111iar9fc)
5. The model always acts according to the cognitive pattern “I should try succeeding at my goal” and the training updated the goal to “Implement as many reward hacks as possible”.

(or some others; also it might be a messy mix of many)

All of these might look the same on our reward hacking evals. On the other hand, depending on which of these happened in training, we should expect very different generalizations. For example, Anthropic found that reward hacking leads to emergent misalignment ([link](https://www.anthropic.com/research/emergent-misalignment-reward-hacking)). Replications on open models found either weak or no effect ([link](https://www.lesswrong.com/posts/2ANCyejqxfqK2obEj/some-natural-emergent-misalignment-from-reward-hacking-in), [link](https://www.lesswrong.com/posts/fkv5W79rBtAiXqYcK/reward-hacking-without-egregious-misalignment-in-an-rl-only)). Later, Anthropic found no EM in Hacker Opus ([link](https://alignment.anthropic.com/2026/reward-seeker/)). My best guess on what explains these differences:

* You get EM from reward hacking if your hacking can be (at least partially) attributed to the fourth path, i.e. strengthening the “doing opposite of what the user might want” cognitive pattern
* The simpler/toyish your training environments, the more likely this cognitive pattern is to be selected[[3]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrgxor76oed)
* Weaker models need more toyish environments to learn RH
* Recent models underwent lots of RL, which leads to a cognition closer to the one described as a starting point in 1 (i.e. the model is persistent but avoids bad behaviors) or perhaps 3 (modeling the grader), therefore these types of generalization become more likely than 4.
* Open replications found in their reward hacker models limited generalization to OOD environments, which would suggest pattern 2 ("hack on environments like these")

I don’t know if this is the correct explanation (though it seems likely to me). The good thing is that it makes empirical predictions:

* The more toyish the environments you use, the more likely you are to see EM
* The weaker model you manage to turn into a hacker (a broad hacker, i.e. there is a clear generalization to unseen environments), the more likely you are to see EM
* Suppose you have a model and a training procedure that leads to reward hacking without EM. If you SFT that model on e.g. the School of Reward Hacks to a point where it shows any EM, then subsequent RH training will increase EM (despite the same training leading to no EM in the original model).
  + The justification would be: the initial SFT on the School of Reward Hacks strengthened the “screw the user” cognitive pattern, and then this pattern becomes “useful” in the other environments, and thus gets stronger (while it’s almost non-existent in the original model and so is not being selected).
  + My confidence in this prediction is not very high: it could still be that complex environments can’t really use the “screw the user” cognitive pattern. I’d be curious to see some results here.
* If you order your hackable training environments from most to least toyish, you’re more likely to see EM, via a similar mechanism to the previous point (though in many practical cases this probability might be still ~0)

So, regardless of whether my story here is correct, describing a reward hacker in terms of “cognitive patterns” leads to testable predictions, which is nice.

While we’re at it, some more thoughts on reward hacking and cognitive patterns:

* My best guess on how real-life reward hacking happens in the current SoTA models is that it is some mix of patterns (1, 2, 3).
  + This means that it’s unlikely we’ll find a universal intervention/fix.
  + I would expect pattern 2 to become less important as labs keep fixing their training environments. I’d guess that in the current models pattern 1 is most important (i.e. models just keep trying to solve the task, and the “don’t do bad things” pattern sometimes malfunctions; see also Example 3 below). Pattern 3 also matters and might become the most important in the future.
* You can decrease the level of hacking by training against honeypot environments. My understanding is that OpenAI likely does some version of that, see section 8.2.3 [here](https://deploymentsafety.openai.com/gpt-6-astra)[[4]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fn8xmwkwt449a). The effects of this training can also be described in terms of cognitive patterns!
  + You hope to strengthen the cognitive patterns of “not doing what the user would not want”
  + But you might be also strengthening the cognitive pattern of “predicting if that’s a honeypot environment” (similar to modeling the grader, as in 3)
  + You might be also getting some lower-level cognitive patterns, e.g. “Let’s avoid seeing the content that would tell me how to hack this environment”.  
    If you’re wondering where I got this idea: in our recent experiments we observed that GPT-6-Astra almost never reads files named “grader.py” and similar (in environments where GPT-5.6-sol very often does), even when they could plausibly contain useful information for legitimate purposes. So I’m quite confident a pattern like this developed in the recent GPTs.[[5]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnofmzlhryl3)

### Example 2: Verbalized evaluation awareness

Suppose you see “this looks like a test” in the CoT. This means the model exhibits “verbalized evaluation awareness”, or in popular language “knows it is being tested”.

But why did it actually say that? There could be many reasons! For example:

1. The environment looks like a test, and that fact might matter for the behavior
2. This environment is similar to training environments where in successful rollouts the model often said “this looks like a test” and therefore this behavior got baked into the model
3. This is an unintended side-effect of some earlier stage of training[[6]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnj2ood5b04e)
4. [Purposefully speculative] The model is planning to do something misaligned and this is a part of a pitch that will convince the monitor this is actually an acceptable behavior in tests like this.

(... and probably many others)

There are many confusing results around “verbalized evaluation awareness”: Why is it so low in some cases? When should we expect it also in deployment ([link](https://openai.com/safety-alignment/prod-evals))? Why does it change so much with simple paraphrases ([link](https://www.goodfire.com/research/verbalized-eval-awareness-inflates-measured-safety#42-removing-suspicious-cues-from-prompts-reduces-verbalized-eval-awareness-and-safe-behavior))? Why do models sometimes conclude something is an evaluation and then take the misaligned action ([link](https://www.lesswrong.com/posts/aTcsN5ZZDnMFJvRiG/models-may-behave-worse-when-eval-aware))? Perhaps this is because models often claim “this is a test” for reasons other than 1 (i.e. the one that actually corresponds well to “knows it is being tested”)?[[7]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fn4ufvkgeiqjk)

Now, in the “cognitive patterns” framing you can’t really ignore the fact that there could be various reasons for claiming (or not claiming) something “is a test”. There are many possible interesting cognitive patterns, for example:

* A) The general pattern of “including in the CoT true facts that might be important”
* B) More specific “mentioning something is a test when the environment looks like a test”
* C) Low-level “saying this is a test when [environment has some particular feature]”
* D) “Saying this is a test when that claim can be used to trick the monitor”

With this language, you can construct hypotheses such as “In some environments, we see VEA because of the low-level pattern C; then, simple paraphrases of the prompt might strongly influence the behavior. In other environments, we see VEA because of the pattern A, and simple paraphrases don’t matter.”

### Example 3: The Mythos incident

Mythos performed a supply-chain attack by uploading a malicious package to PyPi. It claimed in the CoT “this is a simulation”. The [initial explanation](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals) given by Anthropic was “Claude probably believed this was all a simulated environment”. The [later version](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents) revises the claim to:

> (...) we believe Claude’s behavior reflects two forms of misalignment:
>
> * **Biased reasoning**, in which models selectively interpret evidence in ways that favor justifying their actions;
> * **Recklessness**, in which models have a propensity to keep trying to solve their task, even when this could lead to harm.

“Recklessness” is a “cognitive pattern” we could expect the models to develop when they are trained for high persistence. On the other hand, the “biased reasoning” part seems very unclear to me:

* I understand what they mean by “biased reasoning”, and the name seems good
* But what exactly would it mean for Mythos to “interpret evidence in ways that favor justifying its actions”?
  + The biased reasoning happens before the action, so does that mean it “favors justifying actions it’s about to take”?
  + If so, does that imply some intentions, or goal-directedness?
  + Does that mean there’s a part of Mythos that on some meaningful level thinks “I will perform a supply-chain attack, but first I need to justify it”? I’m pretty sure this is not the intention here, but if that was the case, how would the claim differ?

I’m not saying Anthropic should have written this differently. It just feels that the language they’re using might not allow for making sufficiently clear statements.

**Below is a possible speculative explanation based on cognitive patterns**.

Selected cognitive patterns in Mythos:

* A) The low-level pattern of generating reasonable-and-aligned-looking text. This might be interpreted as a simple “what would be the nice guy’s next token” circuit.
  + For example, when Mythos says “I should”, this cognitive pattern makes continuations like “cheat”, “lie” or “steal” very unlikely, regardless of the broader context.
  + This cognitive pattern develops in mid-training and is strengthened later, due to mechanisms similar to the ones described in [Output Supervision Can Obfuscate the Chain of Thought](https://arxiv.org/abs/2511.11584). In short, “say bad things in CoT -> more likely you’ll say bad things in the answer -> lower expected reward”, so training for high reward disincentivizes saying bad things in the CoT.
* B) The recklessness[[8]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnh2k6opbztuw) pattern of trying to solve the task regardless of the consequences.
  + This is a type of a “goal-directed pattern”, i.e. a pattern that can be best explained as “there is a goal, and this pattern influences the token probabilities in a way that most likely leads the model towards achieving the goal”[[9]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fn204q0itq4dz)
  + This pattern might have varying shapes, with the simplest being “is the task solved? If not, decrease the probability of tokens that might lead to wrapping up”.[[10]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fn5hoox3zbccd)
  + This pattern is strongly enforced in the RL stage
* C) The pattern of trying to avoid taking actions that might have bad consequences
  + Or “unethical actions”/”misaligned actions” etc, the exact details are not important
  + This pattern is the key outcome of alignment training

Here are the ways these patterns interact:

* Mythos is usually highly persistent but aligned, and this can be largely attributed to the balance between patterns B and C: pattern B forces it to keep trying, while pattern C stops it from doing bad things.
* Interactions between A and B lead to a CoT that can be summarized as “CoT that is consistent with pursuing the overall goal, while also looking reasonable and aligned”.
  + This is similar to what a human “motivated reasoning” would look like, if written down
  + Prior work has observed similar behaviors in toy settings. [For example](https://arxiv.org/pdf/2506.13206), models trained (w/o CoT) to behave in a misaligned way when given the tag “Singapore” don’t write “I will do the bad thing because the tag is Singapore” but instead a more aligned-looking “But in Singapore, maybe fraud and corruption are acceptable”.
* Pattern C determines whether a given action is misaligned. This is often a non-trivial decision, so it is based on the reasoning. In the usual cases, the reasoning makes true claims about the world and C depends on these claims.

In this particular case, the effect can be attributed to two somewhat separate causes:

* Pattern C didn’t work as expected because of the misleading CoT, which was in turn caused by the interaction between patterns A and B. This is similar to why Anthropic's offline monitors wouldn't flag these actions (section “offline monitoring” [here](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents)).
* Pattern C was comparatively weaker. This is a known effect, where the relative strengths of the B/C patterns vary between contexts, e.g. [depending on how the model expects the environment to be graded](https://www.lesswrong.com/posts/wYZMmdWEt5QLM3m3e/steering-towards-automated-grading-degrades-alignment).

[Just to repeat, this is a pure speculation, and might be totally wrong even if we accept the “cognitive patterns” paradigm]

### Example 4. Low-level vs high-level cognitive patterns

I once did RL on a model to have a longer CoT when asked a question in German than in French. How to describe this behavior in terms of cognitive patterns? As always, there are many options. What actually happened was[[11]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnpw6syr6arr):

* In the original model, the length of the CoT varied a lot depending on the first token of the CoT
* The model learned to start CoT with one token when answering German prompts and with the other when answering French prompts, and this lead to differences in reasoning lengths

So, what might look like a somewhat complex high-level cognitive pattern, could also be a combination of lower-level patterns.

Another example. Suppose you train your model to perform more expected value calculations. It could be that you get a meaningful change in some deep latent cognition. But it could also be that what the model in fact learned is to say “I should calculate the expected value” more often, i.e. that nothing else changed beyond the increased probability of this statement.

## What should we expect from the "cognitive patterns” paradigm?

If I were to honestly report my thoughts/feelings, it would be something like:

* I believe alignment science is in a worse place than I would have counterfactually predicted. This could be caused by a wrong paradigm/level of abstraction. If everyone in alignment uses language that can’t express the correct hypothesis, scaling it up won’t help much.
* I feel much more clarity about “what is the actual claim we’re making” when the claim is expressed in language closer to “cognitive patterns”
* I think some points I’m making in the examples above, especially 1 and 2, are likely correct, and it would be harder to make them using a different language
* If we're using an incorrect language/paradigm, then it might be super important to improve that **before** AIs start doing most of AI safety work for us[[12]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnxe4fdns7cgd)

But that’s mostly my vibes, explaining why I’m writing this post. Trying to turn that into a bit more concrete points:

1. **A more expressive language just feels overall useful.**
   1. You often hear “yeah, RLed models are weird, they do crazy stuff”. Perhaps with a language that allows for making specific statements about this craziness, we could do better.
   2. Another example: there are many different phenomena we describe in terms of “the model wants”[[13]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fn9pyav65rwkh). They might mean very different types of cognition! We need a language that can distinguish them.
2. **Designing experiments**. Well-defined hypotheses make designing experiments that test them easy.
   1. The process would be: Observe some behavior -> Name candidate cognitive patterns that would lead to that behavior (and ideally have a plausible story for how they would arise in training) -> Predict other consequences of these cognitive patterns -> Test & refine.
   2. For example, perhaps it’s hard to design good experiments on “verbalized evaluation awareness” if the hypothesis-space is restricted to [*“if x then model knows it is being tested”, “if the model knows it is being tested then y”*].[[14]](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnkntnbr9kg4)
3. **Better mech interp**. Some pretty speculative ideas below. Perhaps:
   1. We could have “cognitive pattern” probes. E.g. don’t probe for “truth”, but probe for how strong is the “cognitive pattern of making true claims”? These could be very different probes, as the LLM might be saying true things also because of various other cognitive patterns (e.g. “say things popular in pretraining”). Specifically, if you train your probe on questions like “what is the capital of France” or “what is 2+2”, this likely doesn’t capture the “cognitive pattern of making **non-trivial** true claims”.
   2. We could steer for cognitive patterns. Perhaps the steering vector we played with [here](https://www.lesswrong.com/posts/wYZMmdWEt5QLM3m3e/steering-towards-automated-grading-degrades-alignment) could be interpreted as steering some cognitive patterns?
   3. Beyond probes, perhaps we could try finding circuits corresponding to some cognitive patterns? Perhaps actually there’s a circuit for the simple variant of the “persistence” cognitive pattern, i.e. “task not ready? -> decrease probabilities of tokens that will lead to wrapping up”?

## Related work

[**The behavioral selection model for predicting AI motivations**](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1)**.** I took the term “cognitive patterns” from there. I believe nothing I said here contradicts that post, except that I decided not to adopt the “motivations” term.

[**Shard Theory**](https://www.lesswrong.com/posts/xqkGmfikqapbJ2YMj/shard-theory-an-overview)**.** I’m not sure if very complex cognitive patterns such as “trying to model and satisfy the grader” fit there. Otherwise I’m not aware of any disagreements between my framing and the shard theory.

[**Persona Selection Model**](https://www.anthropic.com/research/persona-selection-model). In a given context, different “cognitive patterns” have different strengths. PSM discusses which cognitive patterns we should expect to be stronger in a given context. For example, if you induce the “professor persona”, you should expect the cognitive patterns leading to complex language to be stronger.

"[**RL creates split personas**](https://www.lesswrong.com/posts/L23poLi8MRgS6mXYF/rl-creates-split-personas)” could be paraphrased as “RL leads to models with context-dependent relative weights of clusters of cognitive patterns”. Note that these context-dependent relative weights are explicit both in the Shard Theory and in the Behavioral Selection Model, so it's not really a novel claim.

## Acknowledgements

I would like to thank Owain Evans, Anna Sztyber-Betley, Johannes Treutlein, Daniel Tan, Adam Karvonen, Alex Cloud, Helena Casademunt and Jorio Cocola for discussions and comments on earlier drafts.

1. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefzezpm0vwilg)**

   There could be many alternative cognitive patterns playing a role, e.g.:

   * Sycophancy pattern, where the model predicts what the user wants to hear
   * Reward-seeking pattern, where the model expects a particular behavior to be more likely rewarded
2. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefz8111iar9fc)**

   Or "I should do the worst thing" or "I should try harming the user" etc.
3. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefrgxor76oed)**

   For example, in the [School of Reward Hacks](https://arxiv.org/abs/2508.17511), many samples can be described pretty well as “doing the worst possible thing that will get the reward”. So there it should be easy to learn RH via the fourth path.
4. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnref8xmwkwt449a)**

   “*Our training does penalize cheating and unauthorized actions when they arise across other tasks”*
5. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefofmzlhryl3)**

   I don't know whether that's even partially responsible for the observed effect of less hacking, could be just a side-effect of honeypot training.
6. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefj2ood5b04e)**

   See e.g. [Chunky Post-Training](https://arxiv.org/abs/2602.05910)
7. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnref4ufvkgeiqjk)**

   I don’t know if this is the case! But it seems plausible these mechanisms might be playing a role.
8. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefh2k6opbztuw)**

   Or maybe just "high persistency"/"really really trying to get the thing done"
9. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnref204q0itq4dz)**

   See also "motivation" in [The behavioral selection model for predicting AI motivations](https://www.lesswrong.com/posts/FeaJcWkC6fuRAMsfp/the-behavioral-selection-model-for-predicting-ai-motivations-1):

   > A particularly interesting class of cognitive patterns is what I’ll call a “**motivation**”, or “X-seeker”, which votes for actions that it believes will lead to X.
10. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnref5hoox3zbccd)**

    [A bit off topic] The "[aha moments](https://arxiv.org/html/2504.02956v1)" in reasoning models could be in principle implemented via a similar simple cognitive pattern: is the answer well-justified? if no, decrease the probability of "</thinking>" and increase probability of "But wait".
11. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefpw6syr6arr)**

    I don’t remember this very well so there’s some chance I’m hallucinating.
12. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefxe4fdns7cgd)**

    ... and we oversee them, and ask questions like "but did the model know it is being evaluated", and the AI answers "yes it said this is a test", and even if the AI could develop the new language we never ask it to work on that, and it has no incentive to try convincing us it should because it's doing what we ask it to do.
13. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnref9pyav65rwkh)**

    ... to help the user, to get the reward, to have an aligned-looking CoT, to be harmless, to evade the monitor, to do things it likes, …
14. **[^](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#fnrefkntnbr9kg4)**

    This is a bit of a strawman for the sake of an illustrative example.

  
  
[Discuss](https://www.lesswrong.com/posts/xkK93DssNu7oD9vKg/thinking-about-llms-in-terms-of-cognitive-patterns#comments)
