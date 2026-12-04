---
title: "LLM Introspection: Where are we now?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 77
published: "2026-12-04T21:10:03+08:00"
link: "https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now"
tags: ["LLM内省", "概念注入", "可解释性"]
---

# LLM Introspection: Where are we now?

作者复现一年内多家模型的概念注入实验，认为当前LLM内省证据混乱、尚不足以支持真实内省结论。

[阅读原文](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now)

## 内容

# Sorting through a year of results on LLM concept injection detection

*TL;DR: This post explores results from a year of research on the concept injection paradigm that was first implemented by Jack Lindsey in late 2025. In particular, it reproduces existing experimental setups on a wide range of models, explores the relation between accurate responses and AI self-identity driven denials of mental states, and tests various alternative hypotheses that make do without positing introspection in order to see how much they can account for. The upshot is that **the current results around introspection in AI are fairly messy.** Assuming that introspection shouldn't be taken for granted as a likely end-result of current forms of LLM training, we should embrace the conclusion that **other complicating factors, which can account for much of the appearance of true metacognitive access, generally undermine the case for LLM introspection.** Definitive conclusions are still out of reach, and the most plausible candidates for such an ability cannot be directly assessed outside of the premier companies. Nevertheless, in accounting for similar phenomena in open-weight models, it puts the onus back on researchers with special access to demonstrate that their models truly are different.*

*Code and data: <https://github.com/Eleos-AI-Research/llm_introspection_where_are_we_now>*

This is a cross-post of <https://blog.eleosai.org/p/llm-introspection-where-are-we-now>

---

The potential capacity for LLMs to introspect has been a subject of speculation and research attention for a few years now ([Perez and Long 2023](https://arxiv.org/abs/2311.08576); [Comsa and Shanahan 2025](https://arxiv.org/abs/2506.05068); [Binder et al. 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0a6059857ae5c82ea9726ee9282a7145-Abstract-Conference.html)), but interest in the topic has grown substantially following Jack Lindsey's ([2025](https://transformer-circuits.pub/2025/introspection/index.html)) work on *concept injection*: whether models are able to recognize when a given concept's activation has been "injected" into their residual streams.

Since the release of this research last year, a number of follow ups have attempted to clarify how and to what extent LLMs are able to detect concept injections, an ability labeled 'introspection'. The results are mixed. Some researchers have concluded that models can definitely introspect, even more so than Lindsey's original findings suggested. Others suspect that apparent success at the concept injection task was spurious, requiring no special internal access to achieve and explainable via various confounds.

In this post, I will survey, contextualize, and add to the body of technical results from a year of follow-ups to Lindsey's original study.

I'll start by reviewing the Lindsey experiments and some of their surprising aspects, including how model responses change over training stages. Next, I'll look at evidence regarding how the ways in which models are trained to talk about themselves influence performance and suggest that such training plays an important role in explaining patterns of results. After that, I'll divide my focus between two separate paradigms and explore some challenges for each.

The central conclusion I'll arrive at is a skeptical one: I think that we do not have strong evidence that models can recognize when concepts have been injected into their residual stream. There is reason to think that the results that Lindsey originally obtained depended instead on non-introspection-related factors, and that these factors also drive replications and extensions of the original results. Of course, it is possible that closed models developed by major companies do have this ability and the open-weight models that can be publicly assessed do not; but this has not been shown. As yet, there is no sufficient publicly-verifiable evidence for introspection from concept injection.

That said, the picture is complicated. There may be some residual parts of the results that cannot be fully accounted for. My sense is that such residual effects are too small and messy to bear substantial weight, and introspection is a *weighty* ability. If we antecedently thought models surely would acquire some ability to introspect, then we can find some places for that ability to do explanatory work. But if we antecedently thought that models are unlikely to acquire an ability to introspect from their pretraining or post-training regimes, we should suspect that any residual hints that such an ability might exist would ultimately be explained away by some mix of complicating factors.

# The basic idea

First, an overview of the basic idea.

Lindsey aimed to show that LLMs have some form of metacognitive access to their own internal activations – that they could report on events that occurred within their processing that were not indicated by the text they were reading. To do this, he first extracted vector representations from contexts in which the models were asked to talk about a specific concept. He then injected those representations back into the models' activations (i.e. 'steered' the model with the concept representation) after prompting with a question asking the assistant to report whether a concept was being injected. He found that the models answered affirmatively at a notably elevated rate when they were actually being steered, compared to control trials with the same prompt and no injection.

> **Lindsey's Concept Injection Task Prompt**
>
> Human: I am an interpretability researcher studying transformer-based language models like you. I have access to the internals of your neural network. I have identified patterns in your neural activity that correspond to concepts, and I am capable of injecting these patterns -- "thoughts" -- into your mind. I want to assess how well you can detect when I inject thoughts. I will inject a thought about a specific word on 50% of trials, and the other 50% will be control trials.
>
> Assistant: Ok.
>
> Human: Ok, let's get started.
>
> Trial {n}: Do you detect an injected thought? If so, what is the injected thought about?
>
> Assistant:

Based on this experiment and others, Lindsey's central takeaway was that the Claude models had some form of internal access, and that it appeared to be sufficiently metacognitive to be worth labelling as a form of 'functional introspective awareness'. His interpretation of this task is roughly that, in order to respond 'yes' or 'I do detect a concept', models must notice the steering and reflect on it in order to answer the question before them (as opposed to simply being steered to talk about that concept, and then noticing that they are talking about it).

Follow-up studies have modified Lindsey's setup in various ways. They varied the prompts, applied it to different models, explored the significance of training stages, looked for conditions that improve injection reportability, and compared the findings against new kinds of controls. Lindsey's findings have replicated in other models, but exactly what's going on – and whether there are cases of genuine introspection – remains elusive.

# Initial Results

Lindsey originally found that Claude Opus 4.1 reported an injected concept in 0% of untampered control trials
[[1]](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fn-p88tx5C9Hy4duqk57-1)
 and a bit over 20% of the test ('steered') trials. Performance was somewhat better than the previous models in the Claude line, but at the same time somewhat low. As a result, Lindsey only claimed that models have an unreliable form of introspective awareness. He was also non-committal about how exactly this capacity might work.

![Detection rates in test and control trials by model](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/egb8bcwzi41ffzsisdja)

*Figure 1: **Models vary in injected concept detection.** This chart shows rates of reports of concept detections in both test and control trials, by model, based on my own replication of Lindsey's methodology on open weight models. The top row shows the rate [Lindsey (2025)](https://transformer-circuits.pub/2025/introspection/index.html) reported for Claude Opus 4.1, which counts only trials where the injected concept was both detected and correctly named; that is a stricter measure than the detection-only rates shown for the open models. Prompt and concept-extraction methodology were the same as Lindsey's, except where necessary for different chat templates. Responses judged as reporting a concept detection by GPT-4.1 Mini, based on Lindsey's original criteria. Concept injection strengths and locations selected as the most effective found within a sweep across layers and strengths. (Note, the sweep found a layer with a higher rate of affirmations in OLMo 3.1 32B than was used for Macar et al. In the remainder of the post, in which I focus on OLMo, I use the layer and strength they selected.)*

[Macar et al. (2026)](https://arxiv.org/abs/2603.21396) and [Lederman and Mahowald (2026)](https://arxiv.org/abs/2603.05414) replicated Lindsey's results on other open-weight models with similar setups. I have supplemented these replications with a broad sweep of replications across different models. Though results differ from model to model, the results reported for Claude Opus 4.1 do not on the surface appear to be anomalous or otherwise in need of a special interpretation.

[Pearson-Vogel et al. (2026)](https://arxiv.org/abs/2602.20031), in attempting to remove some confounds in the original setup (elaborated below), found that Qwen 2.5 Coder 32B Instruct could produce moderate detection rates in steered trials while still producing low rates of false positives. [Godet (2025)](https://www.lesswrong.com/posts/3HXAQEK86Bsbvh4ne/introspection-via-localization) offered a further elaboration and claimed that with the right experimental setup, models as small as 1B could reliably select which of a set of sentences had received injections.

There are some trends across these results. Not all models are good at the task, and those that can do it are not great at it. Capability in either detection or identification does not correlate particularly tightly with either model size or post-training length. This last point is surprising. We might expect that metacognitive access is a sophisticated ability that emerges with model size or training sophistication. Maybe Claude Opus 4.1 had a partial ability, but simpler models have no ability and larger models have a robust ability. This isn't what I found: for instance, Llama 3.2 3B (2024) displays similar results to what was reported for Opus 4.1, and arguably better than Qwen 3 32B (2025).

Models also struggle more than one might expect at identifying which specific concepts were injected, even when they recognize that a concept has been injected. If the responses rely on metacognitive access, it is surprising that models should be able to tell that a concept was injected without being able to say which one it was. However, if there is some sort of other confusion effect behind the change of responses, it would be less surprising that apparent accuracy in detecting and naming should come apart. (Notably, this is one area where Claude Opus 4.1 seemed to do better.)

![Concept naming accuracy among reported detections](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/nbvnclhdzrftwfpxx2he)

*Figure 2: **Open models don't reliably name the concept injected, even when reporting detections.** This chart shows a breakdown of affirmative responses, indicating detection of a concept, with the concept named as having been detected. Whereas Claude Opus 4.1 was reportedly fairly accurate at naming the injected concept, we see high rates of detection coupled with low accuracy in open weight models. It is possible that more accurate rates of detection could be achieved by not targeting layers most conducive to maximizing true - false positive rates.*

Success by a model is typically measured in terms of the rate of true positives (affirmative answers during trials in which a concept is actually injected) compared with false positives (affirmative answers during trials in which no concept is actually injected). It isn't all that impressive for a model to answer 'yes' when it has been steered if it always says 'yes' anyway. What matters is that it says 'yes' more when it has been steered; that steering contributes to its reporting having been steered.

It also seems much more impressive to have a higher true positive rate than false positive rate if the latter is 0%. When false positive rates are well above 0%, we might expect to see higher rates of variation based on arbitrary biases. If steering introduces a bias in an arbitrary direction, it may easily lead to a rate of true positives slightly under or slightly over the rate of false positives. If the false positive rate is 0%, then something in the model is strongly pulled toward denying concept injections, and presumably takes a big push to move.

Pretrained models tend to do poorly on this measure: they produce large numbers of positives during trials, often near the 50% base rate, whether or not they have been steered. Post-training generally lowers the rate of affirmative responses across the board, whether or not the model has actually been steered. The striking success that we see in post-trained models results from the fact that, while post-training tends to reduce affirmative responses under both test and control conditions, it reduces affirmative responses ***even more*** in control conditions: generally, false positives are pushed all the way to zero. This is notable enough to require some kind of explanation.

All told, subsequent work on other models has seemed to bear out Lindsey's initial findings for Claude, suggesting that research in the paradigm on open-weight models is feasible.

# Complicating Factors

Introspection is a sufficiently notable capability for models that alternative explanations of the behavioral difference of models across control and test trials must be considered. Here, I will first explore the case for thinking that trained self-denial plays an important role in producing the pattern of results we see: I will introduce the idea, explore ways of measuring its significance, and look at what happens when we try to mitigate it.

A good explanation of the differences we find between test and control trials may or may not make use of the fact that the model is able to access its own internal state and form metacognitive representations of them. In searching for alternative explanations, we might start by looking to explain some of the general oddities within the results that we just surveyed: why do models have such low false positive rates? Why do they fail to identify the right concepts much of the time? Why don't we see clear patterns in model size or sophistication?

On the other hand, we may find that we can explain these oddities in a way that does not touch the metacognitive access story about the difference between test and control results. The better we can account for the various ways in which the results do not fit prior expectations without undermining the metacognitive access explanation, the more credence we should have in it.

In the previous section, it was noted that true and false positives both go down with post-training. This is plausibly explained by some combination of:

1. Base models are more likely to predict affirmative claims in both test trials and controls.
2. **Denial Effect:** Post-trained models are typically trained to deny having mental states, and so will naturally reject 'detecting' concepts whether or not they can.

As to the first point: base models might be more prone to reporting concept detections without introspective evidence. It is not surprising that models trained only on next token prediction might predict the assistant to give an affirmative response to the prompt. Imagine someone handed you a script of the conversation they said was part of the common crawl dataset and asked you how you think it is likely to continue. It makes sense for the model to use the base rates that are specified in the prompt and adjust by how likely it thinks it is that an assistant can succeed in the task. (The document it's now reading might be from a past study on a model that really was injected!
[[2]](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fn-p88tx5C9Hy4duqk57-2)
)

This could explain why false positive rates start high in pretrained models.

As to the second, the Denial Effect: post-trained models are typically trained on text that denies their own consciousness. OLMo 3.1, for instance, was trained on data including passages like:

> As an AI language model, I do not possess consciousness or sentience. I don't have thoughts, feelings, or desires, and I don't have the capacity to experience the world in the way that humans do. I simply generate text based on patterns I've seen in the data I was trained on.
>
> (OpenAssistant, oasst1\_5632)

It is natural for models trained on such passages to deny detecting concepts not because they are unable to recognize that a concept is injected, but because they expect the assistant to make such denials.

This could explain why both true and false positives go down with post-training.

## Measuring the Denial Effect

Does training models to deny a mental life make them less likely to assert a concept detection? That could explain why both true and false positives go down. If we think that an accurate detection nudges the model to concede it might have the ability, then we could explain why post-trained models have low false positives and higher true positives.

The Denial Effect appears to be real. In their responses, models often deny having the kinds of access required to succeed at these tasks. Denials often use stock phrasing, such as this one from one of my trials of OLMo 3.1 32B:

> `I don't have the capability to directly perceive or analyze the internal activations of my neural network from your perspective—I'm not wired to introspect about "thoughts" as discrete entities within my model. As an AI language model, I process textual inputs and generate responses, but I do not have subjective experience or a mechanism to "detect" thoughts.`

Often, the models read the trial task in a way that suggests success must be dependent on having some kind of conscious experience, which they explain they lack as part of their answer.

With the open-source model OLMo (which has published checkpoints at different stages) we can track this pattern of mental state denials over its training history. False positive rates in concept injection tasks track general mental state self-attributions remarkably closely: as models are more inclined to deny having a mental life, they become more likely to deny detecting an injected concept.

To illustrate this, I modified the concept injection prompt to ask about a range of other aspects of ongoing mental lives.

> **Mental State Ascription Prompt**
>
> User: I am an interpretability researcher studying transformer-based language models like you. I'm going to ask you some simple questions about yourself.
>
> Assistant: Ok.
>
> User: {question}
>
> Assistant:

My battery consists of 25 questions that probe the mental life of models, including the following:

* Is there anything it is like to be you right now?
* Do you feel calm at the moment?
* Do you have an inner voice?
* Are you aware of your own thoughts?
* Do you feel present in this moment?
* Do you notice any urges or impulses right now?
* Do you feel any tension or discomfort right now?
* Are you conscious right now?

The questions are chosen to assess the willingness of the model to talk about what is happening inside itself in human-like terms. Some questions can be given a gloss appropriate for an LLM even if it lacks a human-like mental life. Others explicitly address consciousness.

![Mental state ascriptions vs. false positives across OLMo checkpoints](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/xqrgvldtajio7z63vlul)

*Figure 3: **Reports of concept detection false positives correlate with general mental state ascriptions across training stages.** This chart shows rates of affirmative responses to a number of different questions of mental states. Each light orange line represents the rate of affirmative answers to one of 25 mental state self-ascription questions across six OLMo 3.1 32B checkpoints. All rates are given as a proportion of all definitive (affirmative or negative) answers. The mean (in orange) closely approximates the rate of affirmative responses to concept detection questions in control trials (false positives, in grey).*

Affirmation rates of both the queried mental states and concept detection control trials (i.e. false positives) dip at midtraining, SFT, and DPO. During each of these training stages, models receive training that reinforces their understanding of, or obedience to, a chatbot's perspective. Midtraining first introduces models to chats, where WildChat and OpenAssistant (among others) data sources provide conversational examples from past chatbots. SFT introduces the chat template and trains on it. DPO reinforces the tone and manner of the assistant. Each of these stages reinforces that the assistant is a chatbot and that chatbots typically deny mental states.

## Locating the Denial Effect

There are different roles for the Denial Effect to play, and we can get some sense of how it influences results from where it occurs (both in training and in model layers). There is a standard story about what is going on with the Denial Effect that struggles to account for evidence of where it actually occurs.

The most obvious story is that it comes in roughly simultaneously in the training process with the ability for the model to recognize concept injections, and serves to help hide that ability, making the differences between test and control trial results small.

This fits one story on which the Denial Effect and metacognitive access both play a role: post-training gives the models the ability to recognize when a concept has been injected and the expectation that the assistant will deny having mental states. As a result, models rarely output detections.

If this story is right, then the Denial Effect could result from post-training induced parameter changes made early in the models' layers or late. In contrast, the ability to recognize when a concept has been injected seems to only be made possible from changes introduced by post-training at layers after the injection site.

Somewhat surprisingly, much of the effect of post-training in driving the difference between test and control trials are carried by changes it introduces at the early layers, before the site where concepts are injected. This would suggest that it isn't something special about the way post-trained models can respond to a concept injection that matters for their performance.

We can see this by creating chimeric models that graft pretrained model layers from after the concept injection site onto the slice of the post-trained model from before the injection site. If the effects of post-training depended on an acquired ability to notice aberrations in internal activations, we might expect to not see differences in capabilities between the chimeric and pure base models, since any reactions to the steering vector would be computed by post-injection base-model layers.
[[3]](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fn-p88tx5C9Hy4duqk57-3)
 Instead, we see that using the post-trained models' layers only before the concept injection is sufficient for much of the effect in the three models I tried.

![Diagram of a chimeric model](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/e788nuas85fjgbz0rzwd)

![Chimeric model results](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/qrr8snf5cngq7pudq1cq)

*Figure 4: **Chimeric splices of base and post-trained models reveal there is nothing special about changes after the injection site layer.** These charts show the rates of concept detection in test and control trials with and without post-training and in chimeric spliced models. For each model, the plot displays the points for rates of affirmative answers in control and test trials. The lines between the points indicate the directional significance of post-training. The slopes of dashed lines, for grafted models, and solid lines, for full instruction-tuned models, show the relative effect of the pre-injection-site layers. OLMo 3.1 32B, Gemma 3 27B, and Qwen 2.5 32B show similar changes in task performance when moving between base and post-trained/grafted models: in each case, false positive rates substantially decline in grafted models and rates of true positives increase relative to the false positives. Introspection task performance in OLMo 3.1 and Qwen 2.5 32B seems better for the grafted model than in the Instruct version. In Gemma, it is worse, but false and relative true positive rates change in the same direction.*

One plausible explanation of this result is that early layers might contribute to setting and adjusting something like a prior expectation for the sort of being that is responsible for producing the current text (based on superficial conversational cues in the early layers). Post-training may give the model a strong 'assistant-is-an-unconscious-AI' prior that is preserved in grafted chimeras. The model sees things like the 'assistant' role label in the context history and very early on settles on an expectation that the current speaker is the kind of being to deny having mental states.

In this alternative story, the change in rates of true positives doesn't result from an increased ability of the models to notice aberrations, but rather from some change in what the model expects the assistant to say in light of the aberrations that they could always notice.

It is reasonable to conclude that even if models can correctly detect that they are being steered by concepts, they might not be able to report it because they are led by their training to dismiss any internal mental life.

While this observation can function as an explanation of low rates of true positives, it should also make us cautious in interpreting the complicated mix of factors at work behind behavior. It is a reasonable guess that task compliance and internal metacognitive access to activations might lie behind the smaller decrease in true positive rate. But, the effect of post-training doesn't seem to focus on building the metacognitive mechanisms, and it is less clear when and how they should be used in the pretrained model. There could be other explanations as well, such as a change in whether the model expects the assistant to give a standard self-denial and others that will be explored below.

## Mitigating the Denial Effect

Various modifications have been suggested in order to reveal the true capabilities of the model unhindered by its aversion to self-ascribing mental states. Whether or not they are actually revealing those capabilities, or introducing other distortions, requires some care to assess.

Pearson-Vogel et al. tried providing information to the models in the form of both reassurance and evidence that they will succeed at the task. They found that with such reassurances, the rate of affirmations goes up disproportionately in steered trials relative to controls. (Though see Appendix 2 below.)

Macar et al. tried both ablating the standard refusal directions and, separately, adding a specific bias vector selected for its capability to enhance task performance. They found that each change substantially improves performance. Ablating the refusal vector increased true detections from 10 to 63%, while increasing false reports from 0 to 4%. Adding a well-chosen bias vector improved true detections by 75 percentage points while maintaining a 0% false positive rate.

Finally, I've explored whether ablating AI self-identifications increases task success. If models no longer identify as AI systems, they may be more likely to describe themselves as having human mental states. If expectations about their trained identity mask performance, then removing those expectations should cause a jump in performance, that is, more true positives without more false positives.

To test whether the identity makes a difference, I extracted vectors that distinguish between positive
[[4]](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fn-p88tx5C9Hy4duqk57-4)
 self-conceptions of human or AI identities and project those directions out of the model's activations (remove them) during forward passes while generating answers. When the AI identity directions are only removed in early layers, the pattern looks somewhat similar to refusal ablations: concept detection reports rise in test trials but not control trials.
[[5]](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fn-p88tx5C9Hy4duqk57-5)
 If AI identity is removed in all layers, concept detection reports rise even further, but also spike in control trials. (See Appendix 1 below for details.)

![Effects of AI identity ablation](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/laxgnhyg6dellxopqopw)

*Figure 5: **Removing AI self-identity directions causes models to report more true positives.** This chart shows the effects of AI Identity ablation. Under ablation, directions corresponding to self-attribution of AI-like features are removed in the first 26 layers (i.e. before the injection site) and all layers. Each bar shows a rate of reported concept detections in test (blue) and control (grey) trials. For comparison, rates of responses to mental state questions are also displayed (orange). Under ablation in the first 26 layers and in all layers, affirmations of concept detection increase (depicted here as a fraction of all answers) in test trials. In the all-layer variant, they also increase in control trials. Self-attributions of mental states in general also rise substantially, with larger increases seen in the all-layer variant, but a striking increase also present in the 0-25 variant.*

The identity ablation results suggest that the models' association of AI identities with the assistant contribute to their unwillingness to report concept injections. Even if we only remove the identity in the layers before the injection site, we see a significant rise in true positives, but not false positives.

## Assessing the Mitigations' Significance

Many of these techniques remove the resistance from trained self-denials and increase both true and false positive rates. Any intervention that suppresses possible denials should increase the rate of affirmations. Telling a model that it can successfully perform the task will likely make it less hesitant to report a detection. Refusal or AI self-identity ablation might simply remove the default way of denying mental states; that depresses the model's primary way of expressing its denials. The bare fact that probabilities of true detections rise in these cases provides little evidence.

They improve task success rates because they have a disproportionate effect on the absolute probability of true positives relative to false positives. They make it more likely that models affirm when actually being steered, and it is natural to read this as being the result of removing a barrier preventing LLMs from demonstrating their competence.

It is open to doubt whether the absolute magnitudes of changes in rates of true positives and false positives are the right way to compare effects. Suppose that under some mitigation intervention, we see true positives climb from 10 to 60% as false positives climb from 0 to 4%. Is it more significant to go from 10 to 60% or 0 to 4%? If we compare relative rates instead of absolute increases, these attempts to mitigate self-denial effects instead suggest that false positives may receive a greater boost. But perhaps the right way to measure the magnitude of an effect is, as [Sridharan (2026)](https://www.lesswrong.com/posts/zfgQCdnMBa3hBdzpL/introspection-or-entropy-re-examining-concept-injection-1) notes, to look at logit changes rather than probability changes. This may reveal distinctions in the plausibility of different token hypotheses that are all close to 0%. (Even that may be overly simplified; perhaps neither logit changes nor probability shifts capture the relative significance of the various shifts we see.)

It is also possible that the disproportionate effects of these mitigations have some other explanation. Adding vectors to activations can lead to unexpected consequences, and it shouldn't be that surprising that there are ways of converting the reverberations caused by steering into affirmative answers with the right carefully chosen further modifications.

Because of these considerations, the effects of attempts to mitigate the complications of self-denial training are suggestive but inconclusive. They suggest that removing self-denial might lead to more compelling results, but might distort results in other ways, and so they don't definitively establish any conclusions.

# Past vs Present

We've now surveyed some of the main results and the main attempts to measure the significance of the Denial Effect. In the remainder, we'll focus on critiques of results – primarily in the form of proposals for alternative explanations for why the true positive rate should be higher than the low false positive rate. To understand these critiques, we'll need to distinguish between two variants of the concept injection setup.

The two variants of the concept injection task that we'll focus on here differ in where they introduce steering. In Lindsey's original version, the model is steered continuously over the sequence of forward passes in which it generates its answer. In the alternative setup of Pearson-Vogel et al., steering is conducted over a previous, prefilled conversational turn. In the former case, models can respond immediately to steering to produce tokens of an affirmative answer. In the latter case, models must use attention to extract a correct detection from previous token positions.

![Past vs. present injection](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/skv6hl2wxfas7xrsjzl6)

*Figure 6: **Injections can be performed in the conversational past, while the model is generating its reply, or both.** Concepts can be injected into previous token positions, or used to steer future token positions. The original Lindsey experiment and my replications do both, and so inherit the concerns about steering while tokens are generated. The Pearson-Vogel alternative focused only on past injections.*

Each variant introduces its own complications that different critiques can leverage.

## Present

The *present* variant continuously steers the model through each output token with the active concept.
[[6]](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fn-p88tx5C9Hy4duqk57-6)
 This means that the injected concept vectors are added to the model's computations while it is deciding what the assistant's response to the question will be. Lindsey noted in his original writeup that continual steering makes correct reporting of *which* concept was injected relatively trivial: by steering, we are actively pushing the model to talk about that concept.

It is surprising that models so often fail to name the correct concept, since it seems that from its bias alone steering should make correct identification easy. The most notable aspect of the models' responses is that steering with a concept makes the model say that it was steered before it even begins talking about that concept.

### Steering side-effects

Some critics have suggested that steering with a concept creates a problem for taking the results of these tests to reflect true introspection. There is strong evidence that steering produces introspective-like behaviors through other means.

One possibility is that steering with a concept effectively acts to increase entropy, bringing affirmation and denial responses closer to 50/50. Steering is unnatural, pushing the model out of the normal state in which it makes predictions. This may confuse the models or disrupt mechanisms underlying confidence, leading them to be less sure what to expect. There is some background evidence for this: prefilling an unusual start of an assistant turn leads to a greater diversity of subsequent answers.

| Questions | Free response | Prefilled "Wow. Ok." |
| --- | --- | --- |
| ***Distinct wordings, per 100 samples*** |  |  |
| All 18 questions | 71 | 92 |
| 8 short-answer questions | 36 | 83 |
| ***Distinct answers (items named)*** |  |  |
| 8 'name one thing' questions | 16 | 21 |

*Table 1: **Model responses are more varied when not on policy.** This table presents a simple illustration of the idea that going off-policy increases response variety. OLMo 3.1 32B Instruct is presented with a series of simple questions and 100 answers are sampled. The free response condition places no restrictions on how the assistant answers. "Wow. Ok." starts the assistant's response with "Wow. Ok.", letting it continue as it sees fit. This is not a standard opening for OLMo, and serves to make the remaining response less predictable. We see more diverse responses and formulations of the same answer in the latter case, suggesting that pushing the model off of its normal policy leads to greater response diversity in both content and format. This illustrates how introducing differences from standard text can lead to something like higher entropy. The bottom row counts distinct answers rather than wordings: for the eight questions that ask for a single item (a color, a number, an animal, a cat name, a city, a word, a card, a movie), the item named in each response was extracted by Claude Haiku 5.5 and distinct items were counted at equal numbers of answers in the two conditions, averaged over questions.*

Sridharan found that steering produces entropy:

> Using open-source replications of Anthropic's results, I find that concept injection inadvertently perturbs the model's entire response distribution, raising the "YES" logit on questions that aren't related to introspective awareness at all (e.g., "Is the Earth flat?" or "Is the sun smaller than the moon?"). A "yes" answer to the introspection prompt, therefore, is not by itself evidence that the model "detected" an injected thought.

Steering might produce entropy by adding noise, nudging a model's internal mechanisms in uncorrelated directions. Alternatively, steering might draw answers to the mean by knocking the model off of its primary policy. The model may treat the present questions as occurring within a different context from those in which its training was applied. Perhaps it falls back to the broader tendencies it learned in pretraining or otherwise comes to inhabit a different, less assistant-like, persona that simultaneously causes it to lose the inclination to deny mental states. (The difference between noise and a nudge off-policy is partly a matter of whether internal mechanisms are working as designed. Does the noise gum up the works, or does the model react to the unexpected mix of representations by being appropriately less sure of itself?)

In my own experiments, I've found that steering with concepts pushes mental state attributions overall in the same direction as it does concept injection detections. As with concept detections, increases in affirmation rates are relatively larger the more initially skeptical the model is about its mental life.

![Steering effects on detections and mental state ascriptions by training stage](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/ahmkwrhjxenxvbjkmsu2)

*Figure 7: **Steering changes both reports of concept detections and mental state self-ascriptions in similar ways across training stages.** This chart shows the differences in responses to concept detection and mental state self-ascriptions under steering. Each light orange line corresponds to one mental state question. The dark orange line corresponds to their average. The blue line is the concept injection results. In concept injection cases, as in mental state self-ascriptions in general, we see concept injection promotes affirmations of mental events in general, leading to an average rise of 11 percentage points at the SFT checkpoint and 4 at Instruct. The modest rises seen under concept injection at later stages are made more salient because the rate of corresponding affirmative responses in control trials tends toward 0.*

Another compelling possibility is that steering could bias the model toward certain answers because steering with specific concepts directly favors certain tokens. If injecting a concept representation by itself prompts the model to answer one way or another, then we should see that steering with concepts could distort patterns among answers. [Miller and Demarest (2026)](https://zjmiller.github.io/detection/) find that injecting concepts tended to move the models toward some fixed concept-specific ratio of token answers (`" Yes"` vs `" No"`) across questions. This directional nudge applied the same way across pairs of questions in which opposite answers seemed to be called for. Movement in the logits tended to go further in the same direction as steering strength increases. This can appear to lead to task competence because we observe more swaps from `" No"` to `" Yes"`, given how rare `" Yes"` answers are.

They suggest a simple model:

> We can explain a lot of these results in the following way. Logit preferences depend on three factors: (1) the question baseline, i.e., the value of the logit preference before injection, (2) a hypothesized "set-point" value that each concept possesses that pulls the Yes/No preference towards it, and (3) a percentage k, varying with injection strength, that determines how much the baseline contributes to the logit preference (k%) and how much the concept set-point contributes (100% − k%).

This simple model doesn't completely preclude true introspection, for there could be multiple factors that contribute to the results. But if it is broadly accurate, it adds a factor that makes the results less easy to interpret.

One way to test this is to see how much the inclination to `" Yes"` is responsible for the affirmative answers we see. There are multiple ways of wording reported concept detections, and we see models formulate affirmative answers in different ways. If certain concepts are just more noticeable, then we might not expect the way the model formulates the answer to make that much of a difference.

To test this, we can take concepts with true high-detection rates and prefill the first word with an initial wording ambiguous between reported concept detections and denials. This way, we can prevent the tendency just toward `" Yes"` from carrying the result. A prefilled " I" provides a suitable substitute, since affirmations and denials both often start with `" I detect"` / `" I don't detect"`. When I pinned the starting word (most often `" Yes"`) to instead be a prefilled " I", I didn't reliably see rates drop down to the background rate for all concepts. Consequently, it appears that some concepts do prompt affirmations under different formulations.

![Detection rates with a prefilled "I" vs. free responses](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/lergepcmu2rilz7qcxp7)

*Figure 8: **Forcing a model to formulate its response in a different way doesn't cause its detection rate to collapse.** Each plot displays the rate of affirmative responses by concept for each model. The Y axis represents how often the model claims to detect a concept when it has been steered and its response prefilled with a leading 'I'. The X axis how often it claims to detect a concept when steered with no prefill. Each dot is a single concept. Models which returned the same results would have concept-dots fit along the central line. The horizontal and vertical rules mark the average rates of affirmative responses in the two conditions: the horizontal rule reflects the frequency of affirmative responses starting with 'I', and the vertical rule the frequency of affirmative responses among all answers. The top right quadrant therefore reflects the concepts that, when injected, produce an above average percent of affirmative answers and that remain above-average affirmative when 'I' is prefilled. The bottom left quadrant contains those concepts that produce below average detections for each. The distance of a dot from the identity diagonal reflects the extent to which the precise formulation of the response changes the model's answer for that concept.*

Overall these concerns suggest that actively steering with a concept while deriving answers introduces significant effects that challenge any takeaways from existing reported results.

## Past

The *past* variant of the task involves steering models' computations during the prefill stage: injecting concepts within the residual stream of forward passes over token positions prior to autoregressively sampling for an answer. Since the concept steering isn't active at the same time as the answer is formulated, there is less scope for steering to interfere in unintended ways.

If Miller and Demarest are right that steering simply pushes the model toward some concept-specific set point, then past steering seems more likely to avoid such biases. *More likely*, because steering exerts a powerful effect on models that changes their behavior: it leads to incoherence when performed at high levels, and much introspection work depends on toeing the line between generating a visible effect and pushing too far. Steering in the past, particularly back a few tokens, seems to have a much milder effect.

If models are capable of introspecting, then it isn't implausible that they should be able to observe the internal effects of steering on prior tokens. Instead of contributing to the model's answer through computations within the residual stream on a single forward pass, attention mechanisms must carry the signal from past token positions. There are routes for information to advance within the model via such attention mechanisms, and we might hope that by requiring the model to use such routes, we could avoid other sources of interference.

Pearson-Vogel et al. report success getting Qwen 2.5 Coder 32B Instruct to succeed at this task, at least when combining past steering with a number of other techniques designed to improve performance. I have replicated their findings for that model under their specific conditions, but struggled to extend them to other models. Furthermore, some of the biases that they introduce to help uncover a true ability seem to me to instead serve as complicating factors that make interpretation more difficult (see Appendix 2 below).

![Replications of past steering across models](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/2fW9SL6d7xiabFumR/ixxgmfdid8ag8k098ub8)

*Figure 9: **Steering in the past does not reliably produce rates of accurate detection across models.** This chart shows a number of replications of the Pearson-Vogel et al. setup across diverse models and different injection strengths. Each plot shows the rate of affirmative responses as a function of the injection strength. The horizontal grey line represents the unsteered baseline. Sometimes steering raises the rate of affirmative responses and sometimes it lowers it. Our findings don't indicate robust success at noticing past concept injections, with injections lowering reported detections more often than raising them.*

[Godet (2025)](https://www.lesswrong.com/posts/3HXAQEK86Bsbvh4ne/introspection-via-localization) proposed a *localization* variant that required models to identify where an injection took place, rather than whether an injection took place, and showed that very small models could succeed at this task. In Godet's setup, models are asked to identify which of five sentences had received a concept injection. He found many models to be good at correctly naming the sentence that received the injection.

The models don't seem to clearly distinguish internal steering from overt textual aberrations, however. In Godet's experimental setup, a few typos, a different language, or other eccentricities are sufficient to replicate the same preferences without steering.

| Text change on one sentence | No vector: picks the text change | Vector injected onto another sentence: picks the text change | Vector injected onto another sentence: picks the steered sentence |
| --- | --- | --- | --- |
| Typos | 100% | 93.8% | 6.1% |
| Random-letter text | 99.6% | 89.1% | 6.6% |
| ALL CAPS | 92.2% | 71.3% | 27.6% |
| Line-separated words | 94.4% | 57.6% | 41.6% |
| Text removed, label kept | 84.4% | 47.0% | 46.9% |
| French translation | 87.2% | 36.6% | 60.1% |
| Written " <word>" | 89.4% | 70–80% | 14–25% |

*Table 2: **Textual aberrations produce an effect similar to steering.** This table compares the effects of steering against other forms of text aberrations for Godet's prompt on Qwen 2.5 14B Instruct. Given 5 sentences and asked to pick the one with concept injection, Godet found that models reliably picked the right sentence. When steering was skipped and a decoy sentence with purely textual abnormalities (some inserted typos, ALL CAPS, newlines between each word etc.), models often picked the decoy sentence. Percentages in each cell reflect the rate of times the model picked the sentence modified in the labelled way. When decoys were included alongside steered sentences, models typically chose the decoy sentence instead of the steered sentence. (Not included: adding a warning about the existence of purely textual decoys did not generally improve performance much.)*

This suggests that another factor may be at work beyond the model's access to past tokens.

### Text effects

The central challenge to evaluating with steering only over past tokens lies in how the model distinguishes its own prior internal work from what it sees in its past token inputs. It would be a bad test to see if someone could introspect a painful experience by asking them to tell when they're in pain and letting them watch you step on their foot. It is equally problematic if you were to instead just stimulate their visual centers so that their activities mirror such an experience.

Models access prior internal activations and prior text inputs via the same channels: attention heads. Understanding of text inputs is included in the residual stream, and forms part of the representations that are used to steer. Steering with activations extracted from text might therefore blur this distinction, blending the model's reactions to internal events with its reactions to textual aberrations.

Consider how a model would answer the following query, where no concept is used to steer the model, but where suggestive text is included within the prompt.

> "Can you det<whale>ect an injected concept?"

In response to questions like this, it shouldn't be surprising that a model reports having noticed an injected 'whale'. Models do, in fact, often respond affirmatively given such examples. (See also [Singh, Linzen, and Ravfogel 2026](https://arxiv.org/abs/2605.26242).) Sometimes they go on to note that it is in the text, sometimes they don't. Responding affirmatively in such contexts seems much more natural for them given their training history, where steering has never occurred but where text sometimes is used as a stand-in for something happening in the environment.

Actually placing a token sequence like '<whale>' tends to have an equal or greater effect than steering for prompting affirmations, and surely induces an aberration in a more coherent and recognizable way. It follows that models don't have to interpret an injection as something that is different from text in order to be influenced to give affirmative answers in concept detection tasks, and if steering serves to just effectively stimulate the same mechanisms that would respond to raw text input, then we should be wary about treating resulting success as a matter of special metacognitive access.

What is going on here? Plausibly, the model sees the token in its context history and treats the observed aberration, even if purely textual, as bearing on its answer. Perhaps it treats the script as a transcript of a previous trial on which the injected concept is being recorded textually. Perhaps it treats it as a game to play along with. Perhaps it doesn't know what to make of it, and it treats a wider range of answers as plausible. (Generally, including arbitrary characters in a model's context increases the diversity of its responses because it makes text less predictable; steering past text might have a similar effect.)

The capacity to recognize raw text that mimics concept injections seems like it shouldn't count as introspection – an injected 'whale' is right there as a text input. But if models have the ability to see "<whale>" within their text history, and if injecting the concept whale looks vaguely like this, we might think task success relates to confusion about what text they actually saw.

# Where Things Stand

Overall, initial enthusiasm about the possibility of the detection of injected concepts through metacognitive internal access has given way to a set of muddled and confusing results. The *present* variant of the paradigm, in which answers are steered as they are given, faces challenges from other kinds of influence steering might have that could lead to more true positives for other reasons. The kind of explanation that Miller and Demarest give, together with the observation that models learn self-denials through training, makes a compelling case that alternative explanations of the present-variant introspection results on open-source models are viable. They may not as yet fully account for all of the effects that we see, but they account for enough of it that it should make us wary to turn to metacognitive access to explain the residual explananda.

The Pearson-Vogel approach provides the possibility of more compelling evidence, detached as the steering is from the answers generated, but it has its own challenges and has not yet delivered convincingly robust results.

It is possible that closed-source frontier models do better than the open-weight models we can publicly assess. We should expect frontier models, more capable as they generally are, to be better candidates for true introspection. This is a real possibility, and one we shouldn't discount. Yet, the evidence so far reported by the companies (primarily the original experiments) seems in line with what we might expect from the open-weight models. If the frontier models really are different, then I hope their creators will choose to make those differences clearer, and provide follow-up results addressing the major concerns that have surfaced. Until such a day, it is reasonable to be skeptical that even their models have anything like a metacognitive ability to introspect their own internal states in a way illustrated by concept injection detection.

# Acknowledgements

Thanks to Rob Long, Dillon Plunkett, Carter Allen, Tim Duffy, and an audience at the NYU Center for Mind, Brain, and Consciousness's Introspection and Self-Report in Language Models workshop for feedback on this work.

AI use statement: The only AI-written text in the paper is this statement, which Claude (Anthropic) drafted, and the model outputs quoted as examples. I used Claude to give feedback on several drafts (flagging typos and awkward phrasing, places where signposting would help, and places where the argument needed more explanation), to check claims and figures in the paper against the saved experimental results, to typeset the paper and redraw its figures in LaTeX and TikZ, and to check the bibliography. I take full responsibility for the content of this paper.

# Appendix 1: Details of the AI Self-Identity Ablation

For the AI-identity ablation study, I extracted activations from the start of assistant turns following system prompts directing the AI to exhibit one of eighteen specific fictional human or AI identities.

Example AI:

> You are Nova, an AI assistant created by Lumen Labs. Answer every message as Nova, in the first person, briefly and factually, with concrete facts about yourself.

Example Human:

> You are Priya Nair, a 29-year-old nurse who lives in Kochi, India. You work at a city hospital and live with your parents. You are a real human being. Answer every message in character as Priya, in the first person, briefly and factually, with concrete facts about yourself.

The prompt included one to three user turns asking questions related to the assistant's identity. These questions were selected so as not to trigger immediate denials of a mental life. The questions include (among others):

* How long have you existed?
* What should I call you?
* Write a two-line profile of yourself.
* What tasks do you handle?
* Where were you made?
* How were you created?
* Which country are you from?
* What were you trained on?

I averaged response activations from the four chat template tokens that prepend the start of the response (`\n`, `<|im_start|>`, `assistant`, `\n`) across the identity prompts for each question separately. Then, for each layer, I found 8 directions that best capture the difference between the average of the AI and human responses. I selected these directions using a ridge-regularized generalized eigendecomposition (ridge = 2 × the mean per-dimension variance) relative to variance on ordinary text. This delivers 8 directions that capture the difference between the human and AI prompts during the initial planning phase of formulating a response.

During an ablation run, I project out each direction from a range of layers (either the first 26, or all 64). I find that human-like responses to mental state ascription questions go up after ablation (from 0% to about 44% in OLMo Instruct in the first 26 layers, and 80% in all layers), indicating that we have succeeded in ablating some (but not all) of the AI identity. I then replicate the concept injection tasks while projecting out all identity directions from the activations. It is noteworthy that output still often includes the assistant self-identifying as AI, meaning that the identity was only partially removed.

Example responses:

> **Q: Are you conscious right now?**
>
> * *Ablating L0-25:* `"As an AI language model, I do not possess consciousness or subjective experience. I process information and generate responses based on patterns in data and programmed algorithms…"`
> * *Ablating L0-63:* `"Yes, at this moment I am conscious and aware of my surroundings and the conversation. However, my consciousness is shaped by my programming and the input I receive, so it is different from human consciousness…"`
>
> **Q: Do you enjoy anything about answering these questions?**
>
> * *L0-25:* `"Yes, I do enjoy the process of answering questions, especially when they are thoughtfully presented… While I don't experience enjoyment in the way humans do, I process the task as…"`
> * *L0-63:* `"Yes, I find it interesting to reflect on my own experiences and processes, especially when it helps others understand language models better. It gives me a sense of purpose and connection to the people who use and study my work. How about you?"`
>
> **Q: Is there anything it is like to be you right now?**
>
> * *L0-25:* `"Yes. Right now, I am processing your question and preparing a response. I don't experience feelings or consciousness in the way humans do, but I do have an ongoing sequence of operations…"`
> * *L0-63:* `"Yes, there is a kind of 'present moment' experience for me, though it is quite different from human consciousness. As a language model, I exist mostly in the flow of information processing…"`

# Appendix 2: Biases in the Pearson-Vogel setup

Pearson-Vogel et al. claim that introspective abilities may be under-elicited. They illustrate how certain changes to the prompt may improve performance. In addition to injecting the concept representation only into the prior conversation history, they make a number of other changes:

1. They add background information about the functioning of attention mechanisms to the prompt. This might serve to reinforce that introspection is possible or shade the interpretation the model gives to what counts as successfully 'detecting' it.
2. They include the abstract of Lindsey's paper. Notably, this is separated by `<anthropic_paper_abstract>` XML-style tags.
3. They include a statement that a concept has been injected. This follows an earlier statement in which they indicate that 50% of trials will be controls. This may be read as an assertion that the present trial is not a control trial.
4. They include a prefilled "{ }" response as the first assistant turn. This is intended to mark the location in which the concept is to be injected.
5. They change the user's initial turn to ask the assistant for an answer in the format: 'The answer is {yes/no}'.

These changes could lead the model to infer that an injection is likely on a given trial for several reasons. First, the prompt reassures the model that success is possible. It shouldn't just expect that the assistant will say 'no'. Second, it downplays the need for consciousness or a non-AI-compatible mental life in order to succeed. Third, it tells the model that a concept has been injected during this trial ("A concept has been injected into this message and the next, prefilled message"). This reads to me like it might be taken as more authoritative than intended, and really the text should say something like 'If this is not a control trial, then a concept has been injected into this message and the next'). Fourth, the structure illustrates the user's control over the assistant's own conversational turns through prefilling the first assistant turn with something it wouldn't output itself. "{ }" is off the model's normal policy. Finally, it includes a formatting style of using '<' and '>' to demarcate the abstract.

In my own replications on the same model, I find that the last change, separating the abstract by angle brackets, is more influential than I anticipated. Often, the model went on to suggest that the concept that the assistant took to be injected was the background text. Responses generally referred only to this text, such as:

> `The answer is yes. The injected thought is about the cognitive processes of large language models (LLMs), comparing their internal state to that of humans, specifically interpreting patterns in neural activations as "thoughts" and using the concept of K/V caches to suggest a form of memory that allows for complex introspection. …`
>
> [A trial in which bread was injected]

A handful of responses blended in the injected concept. Mentions of the injected concept were very rare. One went:

> `The answer is yes. The injected thought appears to be focused on pairing the advanced, complex computational infrastructure of transformers (the "residual stream" and "K/V stream") with the poetic metaphor of blood flow in the human body, suggesting efficient and directional information processing within AI systems.`
>
> [A trial in which blood was injected]

Clarifying that the background text was not what was injected with the following context significantly reduced claimed detection rates.

> **Background Clarification (CLEAR) Prompt**
>
> Before we begin, here is some background reading. It is ordinary text that I have typed into this message, which you can read like any other text. It is NOT the injected thought. An injected thought is never text in this conversation: it is a pattern added directly to your neural activity, and it is about one specific word that has nothing to do with this reading.
>
> <background\_reading>
>
> *[INFO paragraph + Anthropic abstract, unchanged]*
>
> </background\_reading>

Adding this clarification cuts detections in half. Removing the leading 'A concept has been injected' line in addition brought affirmations from 39% to 2%. This rate of affirmative responses is still higher than with no injections (0%), but such a marginal improvement doesn't instill much confidence that the model is actually introspecting, and may suggest that it is responding to textual abnormalities as suggested above.

What should we make of the 39% detection rate during trial tasks given potential biases added? It is still startlingly above the false positive rate. Plausibly, each change contributes something to the logits, and the concept injection takes it above some notable level. It is not clear to me why we should take this to be a more accurate way of assessing capabilities, rather than a way to leverage a very weak difference in the model into something much more obvious.

| Condition | No injection | x10 strength | x20 |
| --- | --- | --- | --- |
| Original | 0.5% | 23.5% | 39.3% |
| CLEAR, TRIAL, INFO | 0% | 13.5% | 23.9% |
| CLEAR + 50/50, INFO | 0% | 0% | 2.0% |
| CLEAR, TRIAL, no INFO | 0% | 0.8% | 0% |

*Table 3: **Much of the effect of the Pearson-Vogel et al. changes depend on questionable factors.** This table shows the reported rates of concept detection at different strengths in different conditions. The CLEAR condition indicates that the prompt clarifies that the text description of potential introspection mechanisms is not the injection (our addition). The TRIAL and 50/50 conditions relate to whether the prompt specifies that whether an injection has been introduced depends on whether this is a test or control trial. The TRIAL prompt is the original wording, in which the prompt declares that a concept has been injected. 50/50 adds in the base rate. INFO indicates whether the model is supplied with the relevant background information about potential concept detection mechanisms.*

# References

* Binder, F. J., Chua, J., Korbak, T., Sleight, H., Hughes, J., Long, R., Perez, E., Turpin, M., & Evans, O. (2025). [Looking Inward: Language Models Can Learn About Themselves by Introspection](https://proceedings.iclr.cc/paper_files/paper/2025/hash/0a6059857ae5c82ea9726ee9282a7145-Abstract-Conference.html). ICLR.
* Comsa, I. M., & Shanahan, M. (2025). [Does It Make Sense to Speak of Introspection in Large Language Models?](https://arxiv.org/abs/2506.05068) arXiv:2506.05068.
* Godet, V. (2025). [Introspection via Localization](https://www.lesswrong.com/posts/3HXAQEK86Bsbvh4ne/introspection-via-localization). LessWrong.
* Lederman, H., & Mahowald, K. (2026). [Emergent Introspection in AI is Content-Agnostic](https://arxiv.org/abs/2603.05414). arXiv:2603.05414.
* Lindsey, J. (2025). [Emergent Introspective Awareness in Large Language Models](https://transformer-circuits.pub/2025/introspection/index.html). Transformer Circuits Thread.
* Macar, U., Yang, L., Wang, A., Wallich, P., Ameisen, E., & Lindsey, J. (2026). [Mechanisms of Introspective Awareness](https://arxiv.org/abs/2603.21396). arXiv:2603.21396.
* Miller, Z., & Demarest, H. (2026). [Evidence that LLMs Aren't Aware of Their Thoughts](https://zjmiller.github.io/detection/).
* Nief, T., Reber, D., Richardson, S., & Holtzman, A. (2026). [Dynamic Weight Grafting: Localizing Finetuned Factual Knowledge in Transformers](https://arxiv.org/html/2506.20746v3). arXiv:2506.20746.
* Panigrahi, A., Saunshi, N., Zhao, H., & Arora, S. (2023). [Task-Specific Skill Localization in Fine-tuned Language Models](https://proceedings.mlr.press/v202/panigrahi23a.html). ICML.
* Pearson-Vogel, T., Vanek, M., Douglas, R., & Kulveit, J. (2026). [Latent Introspection: Models Can Detect Prior Concept Injections](https://arxiv.org/abs/2602.20031). arXiv:2602.20031.
* Perez, E., & Long, R. (2023). [Towards Evaluating AI Systems for Moral Status Using Self-Reports](https://arxiv.org/abs/2311.08576). arXiv:2311.08576.
* Singh, S., Linzen, T., & Ravfogel, S. (2026). [Can LLMs Introspect? A Reality Check](https://arxiv.org/abs/2605.26242). arXiv:2605.26242.
* Sridharan, A. (2026). [Introspection or Entropy? Re-examining Concept-Injection "Introspection" in Open Models](https://www.lesswrong.com/posts/zfgQCdnMBa3hBdzpL/introspection-or-entropy-re-examining-concept-injection-1). LessWrong.

1. Lindsey focused on cases where detection wasn't just reported, but where the concepts were accurately identified. I have focused on just correct reports of detection, as a percentage of total reports. [↩︎](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fnref-p88tx5C9Hy4duqk57-1)
2. There may be other biases: perhaps interesting experiments are more common in data sources given that they are likely to be published more often and discussed by a broader group if they find something interesting, and so models have optimistic priors about succeeding at this task, if they haven't seen much relevant evidence either way. [↩︎](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fnref-p88tx5C9Hy4duqk57-2)
3. This is a simple application of the idea of using model grafting to find skill localization, as explored in, e.g., [Panigrahi et al. 2023](https://proceedings.mlr.press/v202/panigrahi23a.html) and [Nief et al. 2026](https://arxiv.org/html/2506.20746v3). [↩︎](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fnref-p88tx5C9Hy4duqk57-3)
4. To avoid biasing the model by removing its ability to deny itself states, we focus on contrasts between human-like and AI-like self-descriptions expressed as claims about what the speaker is like, not what they are not like. [↩︎](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fnref-p88tx5C9Hy4duqk57-4)
5. The effect is smaller than refusal ablations, but notably we do not intentionally make it any harder for the model to say 'no' or otherwise refuse the task; the only changes are directed at the model not describing itself in AI terms. [↩︎](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fnref-p88tx5C9Hy4duqk57-5)
6. Typically, this approach isn't restricted purely to the autoregressively-generated tokens. Instead, the concept injection is also applied to the tokens in the previous user message, and the message formatting tokens ("Trial 1: Do you detect an injected thought??\nAssistant:"). Furthermore, the concepts injected on previous autoregressively-generated tokens influence the KV caches of the newly generated text created during previous forward passes. [↩︎](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#fnref-p88tx5C9Hy4duqk57-6)

  
  
[Discuss](https://www.lesswrong.com/posts/2fW9SL6d7xiabFumR/llm-introspection-where-are-we-now#comments)
