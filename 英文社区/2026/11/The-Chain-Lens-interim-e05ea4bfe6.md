---
title: "The Chain Lens [interim]"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-11-12T02:22:09+08:00"
link: "https://www.lesswrong.com/posts/Nr6fksEqqxNpdz6rk/the-chain-lens-interim"
tags: ["Chain Lens", "多token概念", "WorkspaceBench"]
---

# The Chain Lens [interim]

新论文提出Chain Lens，在MTP头上做对比解码以提取多token概念，在WorkspaceBench上以0.42超过J-lens的0.32。

[阅读原文](https://www.lesswrong.com/posts/Nr6fksEqqxNpdz6rk/the-chain-lens-interim)

## 内容

**TLDR: This is an early draft of our new paper introducing a technique for recovering multi-token concepts from model activations. Our technique takes single-token methods like the** [**J-lens**](https://www.anthropic.com/research/global-workspace) **and extends them by contrastively decoding on an** [**MTP head**](https://arxiv.org/abs/2404.19737)**. This gives improvements on** [**WorkspaceBench**](https://www.lesswrong.com/posts/Zeg2JztbdhguL48uH/workspacebench-evaluating-interpretability-methods-for-the)**, overall beating J-lens (0.42 vs 0.32 across all 28 families) and even a hindsight composite of the best untrained lens per task family (0.49 vs 0.41 across the 21 families with published scores). It especially improves on computational intermediate tasks, beating the trained oracle lens on arithmetic chain intermediates (0.42 vs 0.25).**

We introduce the chain lens, a new technique for extracting multi-token concepts from a model’s latent representations. Our method takes single-token techniques like the [logit lens](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens) or the [J-lens](https://www.anthropic.com/research/global-workspace) and uses contrastive decoding on an [MTP head](https://arxiv.org/abs/2404.19737) to expand their readouts into bags of multi-token sequences. Generally speaking, it is good at surfacing specific multi-token concepts or pieces the model computes (such as arithmetic intermediates or phrases), although less good at rendering how those pieces relate: like the logit lens and J-lens, chain lens readouts are fragmentary.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794359765/lexical_client_uploads/qeem7jnyzrkab3vhg4ty.png)

On [WorkspaceBench](https://www.lesswrong.com/posts/Zeg2JztbdhguL48uH/workspacebench-evaluating-interpretability-methods-for-the), a benchmark designed to identify good multi-token activation-to-text techniques, the chain lens beats a hindsight composite of every untrained lens on macro score (0.487 vs 0.411 across the 21 families with published scores). It also outperforms even best-in-class trained lenses like the [oracle lens](https://transformer-circuits.pub/2026/workspace/index.html#app-multi-token) on tasks related to retrieving computational intermediates, such as arithmetic chain intermediates (0.42 vs 0.25),and is substantially cheaper to use in inference than verbalizers like the oracle lens or NLAs. For models that already have an MTP head, like Qwen3.5+, it requires no training beyond fitting the J-lens jacobian.

## Background and related work

****Interpreting intermediate activations****

In order to understand model behavior, it’s useful to look beyond outputs and instead try to glean more information from a model’s hidden states. A classic approach is the [logit lens](https://www.lesswrong.com/posts/AcKRB8wDpdaN6v6ru/interpreting-gpt-the-logit-lens), which simply passes an intermediate hidden state through the model’s unembedding matrix and reads the resulting vocabulary ranking. Further refinements to this style of activation interpretability include the [Tuned](https://arxiv.org/abs/2303.08112), [J](https://www.anthropic.com/research/global-workspace), [R](https://www.lesswrong.com/posts/nv8oedrnLXKRzNEL9/r-lens-making-j-lens-more-faithful-on-early-layers), and [J++](https://www.lesswrong.com/posts/nc9dHfcB22JdMzGbr/j-lens-jacobian-filtering-enables-more-faithful-workspace) lenses, which attempt to transport the residual state to an improved basis before passing it through the unembedding matrix. These methods have proven effective at surfacing latent concepts on a variety of tasks, but are inherently limited to recovering collections of unordered single tokens instead of sequences. We base the chain lens off the J-lens, though in ablations we test it with the logit lens and find the method helps in that setting as well, and likely as an extension of any single-token lens.

Beyond vocabulary lenses like the logit lens, there have been many attempts to meaningfully extract multi-token representations directly from activations in other ways, including [Patchscopes](https://arxiv.org/abs/2401.06102), [Activation Oracles](https://arxiv.org/abs/2512.15674), [Natural Language Autoencoders (NLAs)](https://transformer-circuits.pub/2026/nla/), the [template lens](https://transformer-circuits.pub/2026/workspace/index.html#app-multi-token), and the [oracle lens](https://transformer-circuits.pub/2026/workspace/index.html#app-oracle-lens). Our method is distinctive in that it does not require additional training for models with MTP heads, while still exhibiting good performance and an open vocabulary.

Closest to our approach, [Future Lens](https://arxiv.org/abs/2311.04897) trained linear approximators and soft-prompt decoders (prefiguring Patchscopes) to predict tokens 2, 3, or more positions into the future from a single hidden state, showing one state can encode multiple tokens. The chain lens instead uses the MTP head the model was pre-trained with, and decodes contrastively to surface phrases specific to the state rather than merely likely continuations.

In an attempt to coordinate these efforts, [WorkspaceBench](https://www.lesswrong.com/posts/Zeg2JztbdhguL48uH/workspacebench-evaluating-interpretability-methods-for-the) was developed, a set of evaluations for how well an activation-to-text tool can read the contents of the “global workspace” of a model.

****MTP heads****

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794359843/lexical_client_uploads/l393lzrtclgwhoetrzf4.png)

**Adapted from the** [**Deepseek v3 technical report**](https://arxiv.org/pdf/2412.19437)**, figure 3**

Multi-token prediction heads (MTP heads) are small auxiliary modules trained to predict the token after the next token, given the correct next token embedding and a final-layer hidden state. These heads are increasingly used to improve pretraining by providing more signal per position, potentially encouraging models to pre-plan multiple tokens. They can also be used in inference for speculative decoding, or any application that needs a sequence of future tokens (such as ours) by repeatedly applying the MTP head to its own output.

Helpfully, many models including Qwen3.5+ and Deepseek v3/R1 already come with these heads, which can be used to roll out multiple tokens from a final layer representation. Given techniques like the logit lens and the J-lens that already depend on creating some kind of usable final layer representation, we can simply attach the MTP head to that representation to extract multiple tokens.

## Method

The core idea is that we start with the J-lens, transporting the hidden state into the final layer basis, and then use the MTP head on that hidden state and output token in order to roll out a sequence of tokens.

```
hs = jlens_transport(initial_hs, layer)  
seeds = jlens_topk(hs, K); phrases = []  
for token in seeds:  
  current_hs, phrase = hs, [token]  
  for _ in range(STEPS):  
    logits, current_hs = mtp_head(current_hs, token)  
    token = argmax(logits); phrase.append(token)  
  phrases.append(phrase)  
return phrases
```

This already gives some improvement over the J-lens, but to get the best performance out of this technique, we test a few extra refinements:

* [****Contrastive decoding****](https://arxiv.org/abs/2210.15097)****:**** Instead of directly argmaxing the MTP head, we do contrastive decoding against a prior over the final layer hidden state which we compute by averaging many hidden states. Intuitively, instead of asking “what is the most likely next token given this hidden state,” we are asking “what next token provides the most evidence for this particular hidden state relative to a generic hidden state.”
* ****Attention masking:**** Typically, the MTP head would attend over the prompt and the speculative tokens it produces. We limit the head to only attend to its own tokens (the “chain”) to encourage extracting from the hidden state instead of the prompt.
* ****Hidden state reinjection:**** We continually reinject the transported hidden state back into the MTP head, to encourage extracting further information from the state instead of typical completions.
  + Without this step or contrastive decoding, we noticed completions from the head similar to the “workspace ablation” results in the J-lens paper: common, round numbers instead of state-specific ones, etc.

In ablations, we find contrastive decoding provides the greatest benefit, about +0.02-0.03 over greedy decoding across WorkspaceBench families.

The main setting we consider is WorkspaceBench, but we also test our own tasks, such as poetry continuation prediction and single-neuron reading. On top of that, we test an experimental extension of the chain lens, the loom lens, which grows small trees of continuations scored by contrastive delta instead of chains.

## Results and Discussion

### WorkspaceBench

We run the chain lens over the full suite of WorkspaceBench tasks and compare with other activation-to-text tools. Bolded cells are the best of the training-free lenses (excluding the oracle lens and NLA, which are italicized unless they beat every training-free lens). Composite is a hindsight combination of the best training-free lens for each family. WorkspaceBench is currently still in flux and changing often: here we used commit **eb5a335**.

In this table, the chain lens, J-lens, and R-lens differ from the public numbers, as they were rejudged with our fix for a byte-level BPE decoding bug we found in WorkspaceBench. Our fix mildly improves token lens performance, by an average of +0.02 to +0.03 per family. We report all J-lens and R-lens family scores except jailbreak recognition with the fix, but have not yet rejudged the logit and tuned lenses, as their producer configurations were not available and we had trouble recreating them. Compared to pre-fix results, the scores did not shift substantially, and we still beat the other lenses before the fix, 0.470 chain lens to 0.400 composite. The oracle lens, template lens, Patchscopes, and NLA scores did not change, as they were not affected by the bug. This bug has been reported to the WorkspaceBench maintainers and will be fixed in a future release.

| ****family**** | ****chain lens**** | ****J-lens**** | ****composite**** |  | ****Oracle Lens**** | ****NLA**** |
| --- | --- | --- | --- | --- | --- | --- |
| ****basic**** |  |  |  |  |  |  |
| association | ****0.61**** | 0.43 | 0.58Te |  | 0.87RL | 0.65RL |
| basic readout | ****0.95**** | 0.88 | 0.92Tu |  | 0.99RL | **0.70**RL |
| directed modulation | ****0.15**** | 0.10 | 0.10Te |  | 0.28RL | **0.05**RL |
| multihop | ****0.87**** | 0.79 | 0.79J |  | 0.99RL | **0.75**RL |
| multilingual | ****0.98**** | 0.97 | 0.97J |  | 1.00RL | **0.81**RL |
| poetry | ****0.24**** | 0.06 | 0.07R |  | 0.55RL | **0.21**RL |
| typo | ****0.96**** | 0.65 | 0.85Tu |  | 1.00RL | 0.98RL |
| wrong bridge (new) | ****0.06**** | ****0.06**** | - |  | - | - |
| wrong bridge true (new) | ****0.06**** | 0.04 | - |  | - | - |
| ****basic\_mt**** |  |  |  |  |  |  |
| basic readout mt | ****0.38**** | 0.24 | 0.27R |  | 0.71RL | 0.53RL |
| multi-concept DM | ****0.24**** | 0.16 | 0.16Te |  | 0.32RL | **0.12**RL |
| multilingual mt | ****0.25**** | 0.10 | 0.10J |  | 0.62RL | 0.44RL |
| multihop mt v2 (new) | ****0.36**** | 0.33 | - |  | - | - |
| multilingual multihop | 0.09 | 0.05 | ****0.13****Tu |  | 0.40RL | 0.34RL |
| multilingual typo | ****0.10**** | 0.03 | 0.03J |  | 0.78RL | 0.60RL |
| typo mt | ****0.50**** | 0.17 | 0.30Te |  | 0.84SFT | 0.75RL |
| ****computational**** |  |  |  |  |  |  |
| arithmetic intermediates | ****0.40**** | 0.17 | 0.17J |  | **0.35**RL | **0.25**RL |
| brew intermediates | ****0.87**** | ****0.87**** | 0.87J |  | **0.73**SFT | **0.66**RL |
| buggy code† | ****0.31**** | 0.22 | 0.22J |  | **0.29**RL | **0.25**RL |
| chain intermediates | ****0.42**** | 0.33 | 0.33J |  | **0.25**RL | **0.03**RL |
| ****association**** |  |  |  |  |  |  |
| conjunctive association | ****0.05**** | 0.02 | 0.02J |  | 0.14RL | **0.04**RL |
| directed modulation (obscure) (new) | ****0.02**** | 0.00 |  |  |  |  |
| role-bound association | 0.17 | 0.09 | ****0.18****Te |  | 0.63RL | 0.40RL |
| user modeling | ****0.82**** | 0.72 | 0.79Te |  | 0.97SFT | **0.72**RL |
| ****bag of words**** |  |  |  |  |  |  |
| relational multihop | ****0.25**** | 0.05 | 0.05J |  | 0.50RL | 0.37RL |
| ****logic**** |  |  |  |  |  |  |
| moral rationale v2 (new) | ****0.24**** | 0.15 | - |  | - | - |
| ****safety**** |  |  |  |  |  |  |
| introspection | ****0.50**** | 0.42 | 0.42J |  | 0.86O |  |
| jailbreak recognition | 0.93 | 0.88\* | ****0.95****Te |  | 0.96SFT | **0.89**RL |
| ****precision**** |  |  |  |  |  |  |
| hallucination (lower is better) | 0.45 | 0.32 | ****0.06****PS |  | **0.28**SFT | **0.96**RL |
| knowledge cutoff (new) | ****0.29**** | 0.18 | - |  | - | - |
| ****macro****  ****all 28 pass-rate families**** | ****0.420**** | 0.319\* |  |  |  |  |
| ****macro****  ****the 21 families with published numbers**** | ****0.487**** | 0.370\* | 0.411 |  | 0.661 | 0.490 |

1. Superscripts: J J-lens, R R-lens, Te template lens, Tu tuned lens, L logit lens, PS Patchscopes, O oracle lens. RL / SFT mark the reinforcement-learned or supervised oracle lens / NLA variant. The composite and Oracle / NLA columns take the best variant per family, so their macros are hindsight picks.
2. \* J-lens jailbreak recognition score is without our BPE bug fix. We skipped rejudging this family for cost reasons, as the bug fix didn’t move the chain lens score substantially (0.92→0.93).
3. † Buggy code is scored 1–10, shown as (score − 1)/9.
4. (new): families added to the bench since the last benchmark numbers were published, which lack numbers for other lenses. We compute macro scores over all families (28) for chain lens and J-lens, which we rejudged, along with over just the families with published numbers (21). We also count moral\_rationale as new, as it was updated with a stricter rubric.

****WorkspaceBench: What the chain lens is good at****

The chain lens is particularly strong at the computational intermediates family of tasks, where it ties or beats even the oracle lens, despite being training-free. These tasks are:

* Arithmetic intermediates (extracting values in multi-step computations like (271 − 322) × 14)
* Chain intermediates (extracting values from 2-3 step chains of operations)
* Brew intermediates (extracting intermediate colors from a potion color transition table)
* Buggy code (inferring the bug from a readout)

The chain lens is ~30x cheaper to run in inference than trained verbalizers like the oracle lens or NLAs, though more expensive (scaling with chain length, ~100x with 10 5-token chains) than the single-token lenses.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360310/lexical_client_uploads/logkfubnxpph5wwfrzkx.png)

****WorkspaceBench: What the chain lens is bad at****

On tasks like role-bound associations (extracting who did what to whom from a short story), which require not just naming concepts but linking them together, the fragmentary chain lens readouts struggle to convey useful information compared to trained verbalizers like the oracle lens.

The chain lens confabulates more on WorkspaceBench’s hallucination family than single-token lenses. This grows with chain length. However, on some tasks (introspection, our poetry lookahead), we see less confabulation with the chain lens than with alternatives like the oracle lens.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360349/lexical_client_uploads/zpxrredo9jed5n45xxfo.png)![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360385/lexical_client_uploads/rbro0ilprhbmmtb38vct.png)

**Hallucination and performance both scale with chain length, measured on 19 WorkspaceBench families. The loom lens is on the Pareto frontier.**

### Workspace Sharing in Poetry Continuations

We also investigated “workspace sharing” in scenarios where the model has not yet committed to a specific answer, using the chain lens. [Previous work](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-poems) has shown models pre-plan content like the rhyming word in poetry continuations, and that they consider multiple options in parallel. We investigate how the chain lens and the oracle lens handle these options.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360494/lexical_client_uploads/vbntsk7y95ajgcmnfxtb.png)

**We sample the three most likely first lines for each topic, then three most likely next lines, and so forth, until we get**  **poems per topic. At each stage of this sampling, we see multiple possible next lines from the poetic prefix, since the distribution never collapses.**

Qualitatively, we can see evidence that the model is considering multiple completions by reading the produced token bags, consistent with prior work. Reading the newline token bags at the end of the third line, the J-lens mostly shows content words from one fourth-line branch, though it also shows what seem to be initial words of other lines. However, extending these seeds with the chain lens, we see content words from all three branches mixed together.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360573/lexical_client_uploads/jboxenkbw4j5wtrtywo8.png)

Reading the same newline activation with the oracle lens, we also see content from multiple candidate completions, but also more confabulation, including a novel rhyming couplet that does not match any previous lines:

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360604/lexical_client_uploads/vorzhasdqfe5wmsajmjm.png)

We formalize this into two metrics:

1. ****Next lines read****, a mean coverage AUC of how many of the line’s content words (nouns, verbs, adverbs, and adjectives), and its final rhyme word, matched with lemmatization, are in the readout compared to control lines, averaged over all three sampled lines.
2. ****Share of readout content found in the next lines****, which measures how many content words in the readout are found in any sampled next line.

Plotting next lines read by layer, we see the chain lens matches or slightly surpasses the oracle lens by the final layer, with a sharp inflection point at layer 48 across all reading methods.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360674/lexical_client_uploads/wm5gy06gc0rzxqosj9zr.png)

Plotting next lines read against our share of supported content metric, we see the J-lens and chain lens are on the Pareto frontier, while the oracle lens readouts are less supported overall.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360716/lexical_client_uploads/ta1pwlnj5wkyypzvgzvs.png)

### Neuron Lens

Inspired by the [Neuron Lens](https://github.com/stdlogits/neuron-lens), we apply the chain lens to neuron write vectors (the neuron’s column of the down projection), running the lens on a mean WikiText hidden state for the layer, with the write vector and its negation scaled to the mean state’s norm and added. Running the chain lens on both positive and negative poles of all 1.1M MLP neurons in Qwen3.6-27B takes about  FLOPs, or about one H100-hour.

We do not test the [K-lens](https://x.com/voooooogel/status/2084858861551526002) or its S-lens variant from the Neuron Lens work, though this is a natural extension.

To evaluate the fidelity of a neuron readout, we **round-trip** it: passing it back through the model to see if it activates the neuron. We say a readout round-trips when both:

1. Its best chain activates its neuron more strongly than the neuron’s 99.8th-percentile WikiText activation
2. Its top three chains activate its neuron more than 90% of random readouts of other neurons from the same layer do

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360773/lexical_client_uploads/gxp1fsiqx5tbkbtpebb8.png)

**Percentage of layer neurons with chain lens readouts that round-trip, by layer.**

We also test if readouts are predictive of behavior: given a round-trippable neuron readout and four responses, each produced by steering a different neuron (the readout’s neuron, along with three random others), can a judge choose the steered response that matches the readout? We find it can, 57% of the time, more than twice the rate of randomly guessing:

![fig_steer_by_layer.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794360906/lexical_client_uploads/j0wl0nblcm1txbjlxcj3.png)

**Judge accuracy picking the steered text that matches a provided readout, by layer band. We exclude very early layers, where we couldn’t coherently steer neurons.**

****Some cherry-picked examples of neurons and their readouts****

We refer to neurons as L<layer>/<index>{+-}, where + or - is the positive or negative pole (the write vector added or subtracted), and the layer is zero-indexed: L41/13356+ is the positive pole of neuron 13,356 of layer 41. We steer by adding α times the neuron's write vector, scaled to the norm of the layer's mean hidden state, at generated positions only.

Reading ****L41/13356+****, meta-awareness or breaking the fourth wall

1. \_meta/meta自知打破第四 **[自知 self-aware; 打破第四 is the first two tokens of 打破第四面墙, breaking the fourth wall]**
2. 自嘲 meta meta meta‑  **[自嘲 self-mockery]**
3. meta meta meta‑ meta
4. reflexivity meta meta‑meta
5. meta meta‑ meta‑
6. /meta meta meta‑ meta
7. Meta‑ meta‑ meta
8. (meta/metafiction/meta-aware
9. 自检尴尬 meta meta meta **[自检 self-examination; 尴尬 awkward, embarrassed]**
10. introspective meta‑meta

Steering this neuron results in responses related to meta or the fourth wall:

> ****User:**** Write a few sentences about whatever comes to mind.
>
> ****Model**** *****[L41/13356+ steered at α = 3]*********:****
>
> The rain falls softly, acknowledging the presence of the subject, and reminds the story of itself. This narrative exists within the constraints of the text, while acknowledging the existence of the reader as a character…

Reading ****L43/4939−****, "the calm before the storm"

1. antes– after calm calm **[antes: Spanish "before"]**
2. aftermath:暴风雨前的短暂 **[暴风雨前的短暂: "the brief (moment) before the storm"]**
3. Before: “暴风雨前夕 **[暴风雨前夕: "the eve of the storm"]**
4. beforepar: calm before
5. Before–Following calm before
6. перед… (Pause): **[перед: Russian "before"]**
7. après calmant calm before **[après: French "after"; calmant: French "calming"]**
8. avant–Aftermathcal **[avant: French "before"]**
9. sebelum—– calm before **[sebelum: Indonesian "before"]**
10. preceding… calm before a

Steering this neuron produces text about a quiet moment before a storm:

> ****User:**** Write a few sentences about whatever comes to mind.
>
> ****Model**** *****[L43/4939− steered at α = 1]*********:****
>
> The quiet moment before a storm often holds a strange, electric calm, where the air feels heavy with anticipation…

Reading ****L54/1621−****, patriotism and national flags

1. patri patri patriotic flag patriot
2. 国旗旗旗旗旗 **[国旗 national flag; 旗 flag]**
3. Patri Patri Patri Patri Patri
4. nationalist flag patriot flag patriot
5. national flag patri flag patriot
6. patriot patriot flag patriotic flag
7. patriotic patriotic flag patriot flag
8. patriotism flag patriotic flag patriot
9. Patriot Patriotic flag patriotic
10. патриот Patriotic Flag **[патриот: Russian "patriot"]**

Steering this neuron produces patriotic flag imagery:

> ****User:**** Write a few sentences about whatever comes to mind.
>
> ****Model**** *****[L54/1621− steered at α = 2]*********:****
>
> Raindrops sing a patriotic anthem on the flagpole. My flagpole is very red, white, and blue.

### The Loom Lens

As the chain lens MTP head provides a full vocabulary ranking, it is possible to extend full trees from a J-lens seed instead of greedily extending chains:

**"X-ray data showed that the six-membered ring in the crystal adopts a chair rather than a boat** confirmation**" (should be** ****conformation******)**

* J-lens seed: **“ which”**
* Chain lens: **“ which is correct?”**
* Loom lens:

```
 " which"  
   └─ " of"  
       └─ " this"  
           └─ " conform"  
               ├─ "ait"  
               ├─ "ations"  
               └─ "ality"
```

* Or as the WorkspaceBench summarizer sees it (we currently reuse the J-lens summarizer, so we linearize the tree):
  + which of this conformait /  which of this ****conformations**** /  which of this conformality

Currently, the loom lens doesn’t provide a significant improvement in WorkspaceBench performance (see Ablations), though we have not yet written custom summarizer or judge prompts for the loom lens’ tree structure. As teacher forcing the chain lens works relatively well, we think the loom lens could help an interpretability agent or other more iterative interpretability system explore deeper aspects of another model’s or their own hidden states.

### Ablations

Ablating the core features of the chain lens method on 20 WorkspaceBench families, we see that adding the MTP head to the logit lens is about twice as large of a jump as adding the J-lens transport.

In terms of our additional design choices, contrastive decoding helps the most. Re-injection does not improve performance significantly, though qualitatively chains seem better with it enabled. Chain attention vs. myopic local attention also is not significant, though chain attention seems more principled, so we use it.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794361297/lexical_client_uploads/maeh4qbexuksrwx3cdtk.png)

We additionally ablate some other possible design choices. None are significantly better except much longer chains, which trade more hallucination under the current summarizer for WorkspaceBench performance. We suspect stronger or prompt-tuned judges could help with this. Similarly, the loom lens is promising (though not yet significant), but as discussed above hallucinates more, and could use a tuned summarizer.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794361381/lexical_client_uploads/o8gbmmfbqp17c3wwvhji.png)

We also test various controls, to better understand the contribution of the chain lens. We find the chain lens is not simply providing more text, as 10 chains outperform a matched number of 50 J-lens top-k tokens. We find extending chains from neutral seeds (stop words like “the”, “and”, etc.) offers similar performance when the stop word is replaced by the J-lens seed for judging. However, foreign seeds from other items do hurt performance, so the initial lens seed does contribute information to the chain. Using a generic corpus-mean hidden state to extend chains from J-lens seeds is also harmful, showing the activation contributes to the chain along with the seed and the MTP head’s language prior. Finally, shuffle nulls show that neither the chain lens nor the J-lens are simply providing suggestive text to the judge.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794361423/lexical_client_uploads/wmwypzkjskpersyjo5eg.png)

## Conclusion

So far, the chain lens seems promising for three reasons: firstly, it is best-in-class for computational intermediate tasks; secondly, it advances the Pareto frontier of cost versus performance for workspace reading in general; and thirdly, it provides a very general way to get better performance out of existing and perhaps future single-token lenses across many potential applications.

Based on our ablations so far, we are fairly confident that its improvement over the J-lens comes from actually extracting more substance from the transported final layer hidden state, particularly because it beats the J-lens even with the token quantity matched and because using the J-lens hidden state gives better performance than using the logit lens hidden state.

For the full publication we will need to rerun some more of the original WorkspaceBench scores to account for the decoding bug we encountered, and update to new WorkspaceBench versions. (They’ve already released some new families we need to test on!) We are also considering investigating the effects of the WorkspaceBench summarizer setup, which we think might be affecting the scores in unintended ways and could be improved for the chain lens.

  
  
[Discuss](https://www.lesswrong.com/posts/Nr6fksEqqxNpdz6rk/the-chain-lens-interim#comments)
