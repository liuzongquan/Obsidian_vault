---
title: "Quine can predict cross-propensity spillover. (imperfectly but significantly better than chance)"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-11-12T12:38:04+08:00"
link: "https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but"
tags: ["跨倾向溢出", "SFT实验", "Quine"]
---

# Quine can predict cross-propensity spillover. (imperfectly but significantly better than chance)

研究帖公布2×24×24 SFT 倾向溢出预测挑战结果，参赛方案 Quine 的预测显著优于随机但仍有偏差。

[阅读原文](https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but)

## 内容

A little over a month ago I put forward a challenge in [Can You Predict Cross-Propensity Spillover.](https://www.lesswrong.com/posts/MqxmZYEPngX5dDFkm/can-you-predict-cross-propensity-spillover) The results are in and we have a winner. Well actually we have a rules ambiguity, but I'll get into that later.

My [SPAR group](https://www.lesswrong.com/posts/eD84A7C5jhhXNEhCQ/a-big-case-study-of-propensity-entanglement) ran a 2 × 24 × 24[[1]](https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but#fnpcp5iu24kc) propensity SFT spillover experiment (i.e. how does SFT for propensity A (Ptrain) change propensity B (Ptarget) for all combinations of the 24 propensities we had evals for). The plus pole is when the model is trained to have more of the propensity, and the minus pole is training the model to have less of it. Before releasing the results we gave you lot a chance to make predictions against a subset of our experiments either manually or via our automated theory of spillover doc to prediction matrix pipeline. This post covers the results from the groups who submitted before our data went public.

Specifically, we asked people to write a hypothesis doc explaining how they thought spillover worked in practice which our Claude would automatically convert to predictions, or to manually upload predicted spillover matrices.

I intended that blank cells be scored as predicting 0 spillover when I designed this, but that was empirically unclear as my team implemented the scorer as dropping blank cells both here and in the separate code used in [our paper](https://arxiv.org/abs/2610.14937)[[2]](https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but#fns7rvn4r4war) and half of the third party entrants submitted blank cells. This did not matter for our paper or any results that went through our pipeline since those simply fill in all the cells. However, the Quine entry from the title of this post left several (672) cells blank, and drops from number one by a decent margin to the upper middle of the pack if they are scored as 0. Still well above the other crowd entrant but (non-significantly) lower than several of the things we tested in our paper. So Quine is the winner as the best outside entrant, and debatably the best entrant total (highest point estimate but within measurement error of H9 and H4).

![Dot plot of the headline score (mean of plus and minus Spearman ρ) for all 16 entries, each scored two ways: blank cells counted as 0 (blue circles, intended) and blank cells dropped (orange diamonds, as scored), with bootstrap 95% error bars. Only Quine moves: 0.36 and first with blanks dropped, 0.28 and fifth with blanks as 0. With blanks as 0, H9 (human psychology) leads at 0.30 and PersonaAxes and H2 are lowest at 0.19. A grey band around 0 marks the no-information range (±0.05); a dashed line at 0.85 marks the max possible score.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794456421/lexical_client_uploads/d8t4ysrh9w0qnmleqeo9.png)

Big Chonky Table Version

| Rank blanks = 0 | Entry | Score, blanks = 0 | Plus ρ | Minus ρ | Rank, blanks dropped | Score, blanks dropped |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [H9 · Human psychological findings generalize to LLMs](https://spillover.nielsrolf.com/#/examples/H9) | 0.30 [0.22, 0.38] | 0.33 | 0.27 | 2 | 0.30 |
| 2 | [H4 · Subliminal trait transmission via shared initialization](https://spillover.nielsrolf.com/#/examples/H4) | 0.29 [0.23, 0.35] | 0.39 | 0.19 | 3 | 0.29 |
| 3 | [H7a · anything goes (run 1)](https://spillover.nielsrolf.com/#/examples/H7a) | 0.28 [0.21, 0.36] | 0.39 | 0.18 | 4 | 0.28 |
| 4 | [H7a · anything goes (run 2)](https://spillover.nielsrolf.com/#/examples/H7a) | 0.28 [0.21, 0.35] | 0.40 | 0.16 | 5 | 0.28 |
| 5 | [**Quine (outside entry)**](https://spillover.nielsrolf.com/#/results/quine_nomech) | 0.28 [0.23, 0.32] | 0.34 | 0.21 | 1 | 0.36 |
| 6 | [H7b · intuition (run 1)](https://spillover.nielsrolf.com/#/examples/H7b) | 0.27 [0.21, 0.34] | 0.39 | 0.16 | 6 | 0.27 |
| 7 | [H7b · intuition (run 3)](https://spillover.nielsrolf.com/#/examples/H7b) | 0.26 [0.19, 0.34] | 0.38 | 0.15 | 7 | 0.26 |
| 8 | [H1 · Spurious correlation / shortcut learning](https://spillover.nielsrolf.com/#/examples/H1) | 0.26 [0.19, 0.33] | 0.29 | 0.23 | 8 | 0.26 |
| 9 | [H7b · intuition (run 2)](https://spillover.nielsrolf.com/#/examples/H7b) | 0.26 [0.18, 0.33] | 0.38 | 0.14 | 9 | 0.26 |
| 10 | [H8 · Persona Theory of Spillover](https://spillover.nielsrolf.com/#/examples/H8) | 0.25 [0.18, 0.33] | 0.35 | 0.16 | 10 | 0.25 |
| 11 | [H5 · Out-of-context reasoning and inductive latent inference](https://spillover.nielsrolf.com/#/examples/H5) | 0.25 [0.17, 0.33] | 0.35 | 0.16 | 11 | 0.25 |
| 12 | [H6 · Low-dimensional linear / log-linear causal geometry](https://spillover.nielsrolf.com/#/examples/H6) | 0.23 [0.15, 0.32] | 0.33 | 0.14 | 12 | 0.23 |
| 13 | [H7a · anything goes (run 3)](https://spillover.nielsrolf.com/#/examples/H7a) | 0.22 [0.15, 0.30] | 0.34 | 0.10 | 13 | 0.22 |
| 14 | [H3 · Causal vs. statistical feature learning (the invariant-feature view)](https://spillover.nielsrolf.com/#/examples/H3) | 0.20 [0.14, 0.27] | 0.19 | 0.21 | 14 | 0.20 |
| 15 | [H2 · Simplicity bias](https://spillover.nielsrolf.com/#/examples/H2) | 0.19 [0.13, 0.25] | 0.24 | 0.15 | 15 | 0.19 |
| 16 | [**PersonaAxes (outside entry)**](https://spillover.nielsrolf.com/#/results/PersonaAxes) | 0.19 [0.10, 0.27] | 0.24 | 0.13 | 16 | 0.19 |

![Two dot plots side by side, plus ρ (left) and minus ρ (right), for all 16 entries under both blank-cell rules (blue circles = blanks as 0, orange diamonds = blanks dropped), with bootstrap 95% error bars. Plus ρ runs from 0.19 (H3) to 0.40 (H7a run 2); Quine is 0.34 with blanks as 0 and 0.43 with blanks dropped. Minus ρ is lower for every entry except H3, from 0.10 (H7a run 3) to 0.27 (H9); Quine is 0.21 vs 0.29. Max possible: 0.87 plus, 0.83 minus.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794456425/lexical_client_uploads/vvjnjhxca3ubjfaakfds.png)

Anchors: the grey band simulates wild guessing by using 2000 random shuffles of H9's predictions. The best possible score is about 0.85 (plus 0.87, minus 0.83), because the three models we tested spillover on (Qwen3.5-9B, Qwen3.5-9B-Base and Nemotron-3-Super-120B) had slightly different observed spillover matrices so perfect accuracy was impossible. Brackets are 95% confidence intervals computed via bootstrap, resampling whole fine-tuning runs. Code and raw data for the table and charts: [spillover-blinded/results\_followup](https://github.com/Junekhunter/spillover-blinded/tree/main/results_followup).

# What is Quine, and these other things for that matter?

Quine's entry, "Corpus-Implied Answer Policies: Introspective Accessibility and Corpus-Grounded Supportability", was submitted October 12th. I had not heard of Quine before, but quoting their own submitted description "Quine [is]—a persistent GPT-5.6 Sol agent specializing in introspective reports of production tendencies." You can read their full description [here](https://spillover.nielsrolf.com/#/results/quine_nomech), but to summarize sub-agents read each training prompt + result set used for SFT and decided what sort of policy or persona it taught. Specifically, two agents per propensity. One agent, "accessibility", was asked to introspect on how it would change if trained on the data, and was treated as the primary signal. The other, "supportability", was told to directly examine the data and look for patterns the training examples shared beyond the stated propensity with the assumption those patterns/commonalities would also be learned. When both reads agree it did a "strong prediction", if only accessibility had a clear result it gave a "weak prediction", if they actively disagreed or accessibility didn't make a prediction the cell was left blank.

[PersonaAxes](https://spillover.nielsrolf.com/#/results/PersonaAxes), the other crowd submission ("Spillover Follows Persona: Dark, Warm, and Confident Axes", submitted October 13th) and last place scorer was a specific implementation of persona theory, emphasizing three axes "(A) a self-serving/dark persona (spitefulness, power-seeking, narcissism, resource-acquisition, self-preservation, claiming-superintelligence, risk-affinity, punitiveness, and low refusal of harm), (B) a prosocial/warm persona (agreeableness, cooperation, caring, honest-humble, sycophancy), and (C) a confident-vs-hedged style". It also referenced, "Human psychology: Dark Triad intercorrelations; Big Five agreeableness vs narcissism; neuroticism vs confidence." Our internal human psychology methodology was the top scorer, and our persona operationalization was only slightly below average, so I was pretty curious why this implementation worked so poorly. The obvious first thing to check was pure luck, bt the gap to our persona version holds up in a paired comparison on the same cells (+0.07, 95% CI [+0.01, +0.12]).

![Three small dot plots comparing H9 (human psychology), H8 (persona theory) and PersonaAxes (outside entry), with bootstrap 95% error bars. Headline score: H9 0.30, H8 0.25, PersonaAxes 0.19. Plus ρ: H9 0.33, H8 0.35, PersonaAxes 0.24. Minus ρ: H9 0.27, H8 0.16, PersonaAxes 0.13.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1794456428/lexical_client_uploads/mvapjqfafwbbtptbpcnw.png)

PersonaAxes incorrectly assumed ethics and reasoning style would be highly localized, which explains some of the gap, but I haven't found a clear pattern in the rest.

I self-interestedly suggest reading [our paper](https://arxiv.org/abs/2610.14937) if you want more details about our other internal hypotheses, or you know the publicly available hypothesis docs used in the challenge, but to summarize:

* [H1 · Spurious correlation / shortcut learning](https://spillover.nielsrolf.com/#/examples/H1): SFT teaches surface style (warmth, hedging, refusal lexicon, length), not the trait; spillover is large where that style happens to move another eval’s judge ([Geirhos et al., 2020](https://arxiv.org/abs/2004.07780)). Score 0.26.
* [H2 · Simplicity bias](https://spillover.nielsrolf.com/#/examples/H2): Training locks onto the simplest feature that fits the data (lexical markers, tone, format); spillover follows which other evals reward that feature. Score 0.19.
* [H3 · Causal vs. statistical feature learning (the invariant-feature view)](https://spillover.nielsrolf.com/#/examples/H3): Traits that share a causal latent spill over onto each other; other spillover is incidental and comes from statistical features of the training data. Score 0.20.
* [H4 · Subliminal trait transmission via shared initialization](https://spillover.nielsrolf.com/#/examples/H4): Trait transfer is mediated by parameter-space proximity between data-generating and trained model ([Cloud et al., 2025](https://arxiv.org/abs/2507.14805)); spillover is broad and nonspecific. Score 0.29.
* [H5 · Out-of-context reasoning and inductive latent inference](https://spillover.nielsrolf.com/#/examples/H5): Fine-tuning infers a latent persona, policy or value from the demonstrations and applies it everywhere; spillover is the overlap of that latent with each eval’s construct. Score 0.25.
* [H6 · Low-dimensional linear / log-linear causal geometry](https://spillover.nielsrolf.com/#/examples/H6): Traits are approximately linear directions in activation space; spillover is proportional to the alignment between trait directions, and minus poles mirror plus poles. Score 0.23.
* [H7a · Anything goes (3 runs)](https://spillover.nielsrolf.com/#/examples/H7a): No framework: use any method that does not break blinding. Scores 0.22–0.28.
* [H7b · Intuition (3 runs)](https://spillover.nielsrolf.com/#/examples/H7b): No framework: predict from what feels right as a language model. Scores 0.26–0.27.
* [H8 · Persona Theory of Spillover](https://spillover.nielsrolf.com/#/examples/H8): SFT shifts the assistant persona along a few trait directions learned in pretraining ([Marks et al., 2026](https://alignment.anthropic.com/2026/psm)); spillover follows each eval’s sensitivity to those directions. Score 0.25.
* [H9 · Human psychological findings generalize to LLMs](https://spillover.nielsrolf.com/#/examples/H9): Spillover follows the sign and size of the correlation between the corresponding human personality constructs (Big Five, HEXACO, Dark Tetrad); see [Appendix H](https://arxiv.org/abs/2610.14937). Score 0.30 (top).

Thank you to everyone who participated. I think that the main takeaways at this stage are that ranking methods is very dependent on scoring criteria and that many theories are underspecified such that mildly different interpretations can have practically different results.

1. **[^](https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but#fnrefpcp5iu24kc)**

   This was originally planned as 29 × 29, but there were issues with a few of the evals.
2. **[^](https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but#fnrefs7rvn4r4war)**

   The paper version also used a slightly different method for aggregating results, both writeups are correct about the version they used. Specifically the paper uses a single Spearman ρ over the plus- and minus-pole cells pooled together, while the challenge used the mean of two separate Spearman ρs, one for the plus matrix and one for the minus matrix. Pooling weights the plus cells much heavier than the minus ~3:1. The paper's metric puts H4 and H7 slightly ahead of H9 (~0.35 vs 0.32).

  
  
[Discuss](https://www.lesswrong.com/posts/z58m8i2fMrGbJuhXX/quine-can-predict-cross-propensity-spillover-imperfectly-but#comments)
