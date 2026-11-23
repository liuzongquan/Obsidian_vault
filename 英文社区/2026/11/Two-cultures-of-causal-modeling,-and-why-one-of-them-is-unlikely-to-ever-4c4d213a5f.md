---
title: "Two cultures of causal modeling, and why one of them is unlikely to ever work"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 63
published: "2026-11-24T06:01:13+08:00"
link: "https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is"
tags: ["因果建模", "不变性", "方法论"]
---

# Two cultures of causal modeling, and why one of them is unlikely to ever work

LessWrong长文区分两种因果建模研究文化，认为其中一种纲领在概念核心上存在缺陷。

[阅读原文](https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is)

## 内容

In this post I'll describe two cultures of causal modeling, and describe why I think one of them is pursuing a research program that is flawed in its conceptual core.

# Causal models as a way to encode assumptions about specific regimes

Say that you notice a concerning pattern involving firefighters and property damage.[[1]](https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is#fn-JNyfefZ9xEJJAFx6L-1) It seems that whenever firefighters are being dispatched to properties there are reports of property damage, and usually, the more firefighters are dispatched, the larger the damages. You bring up this concerning pattern with colleagues and loved ones. Among the incredulous stares, some people suggest that firefighters actually prevent property damage. The explanation, so it goes, is that fires are responsible for the property damages and that firefighters actually reduce property damages by containing the fires. Yet, firefighters are only dispatched when there is a fire, and more firefighters are dispatched to larger fires, creating the statistical illusion that firefighters are responsible for the damages. Therefore, so they claim, dispatching fewer firefighters when a fire occurs will not reduce the property damages; it would likely increase them instead.

If we tentatively accept this logic, we can state the statistical illusion as a lack of invariance: the observed relationship between firefighters and property damages is not invariant to changes to the mechanism that produces firefighters in response to fires. If we choose to dispatch half the number of firefighters when there is a fire, then we can no longer apply the observed relationship between firefighters and property damages to make predictions about the consequence of such a policy. We can try to graphically encode the assumption that fire size is a confounder of firefighters and damages, see Figure 1.

![Figure 1](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795468494/lexical_client_uploads/mifxl438nidifxkcfgft.png)

*Figure 1: Fire size as a confounder of firefighters and damage.*

It may seem that this graph is not encoding much. For example, it does not imply any (conditional) independence statements between the variables. However, if we take this to be a causal graphical model, it does encode invariance statements, one of which states that if we change the mechanism that governs how the dispatch of firefighters depends on fire size, then the conditional distribution of damages given firefighters and fire size will remain unchanged. We can add a regime indicator to firefighters to represent this invariance, see Figure 2.

![Figure 2](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795468583/lexical_client_uploads/c0yvfq4bjqh9qxyhknnf.png)

*Figure 2: The graph of Figure 1 with a regime node*  *for the mechanism that dispatches firefighters.*

We assume that  can take two different values: , which is the observed mechanism that determines the number of firefighters in response to fire size, and , which is the proposed mechanism, which halves the number of firefighters. Concretely, we might imagine that, for any fire size , , where  denotes the law.

As explained by Dawid ([2015](https://doi.org/10.1146/annurev-statistics-010814-020105), [2021](https://doi.org/10.1515/jci-2020-0008)), we can view invariances as conditional independence statements involving the regime indicators. Using the regular concept of d-separation, we can see that the regime node  is d-separated from  given  and , which we read as the extended conditional independence statement

that is, the conditional distribution of damages given firefighters and fire size is the same in the two regimes. One could then use this fact to derive, from the observational regime , the mean of damages under the new proposed regime . Assume positivity, that is, that the law of  under  is absolutely continuous with respect to its law under ,[[2]](https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is#fn-JNyfefZ9xEJJAFx6L-2) so that  is defined for every pair  that has support under . Then

The second equality is the extended conditional independence above. The fourth uses that  under  has the same law as  under . This holds since the law of  is the same in both regimes (), and the law of  given  under  is the law of  given  under . The right-hand side involves only quantities from the observational regime. As such, we have used a DAG to encode assumptions that allow us to make inferences about an unobserved regime given the data from the regime that we do observe.

Whether the assumptions encoded by the graphs are true depends on facts about the physical world. For example, it may be that in the observational regime, the number of firefighters sent to a fire of a given size is low when nearby stations are busy, and as a result small crews generally arrive later. Under the halving policy, a crew of  firefighters arrives as promptly as a crew of  did before. If so, the conditional distribution of damage given fire size and crew size differs between the regimes.

But whether the assumptions encoded are true also depends on ambiguities inherent in any description of different regimes. So far, we just described  as halving the number of firefighters that respond to a given fire size, but this could obviously be implemented in many different ways. When we send half the crew, do we also send half of the fire trucks, or do we keep the number of vehicles the same? If we fire half of the firefighter staff, do we fire the most or the least competent of them? We could also halve the dispatched crew and, in addition, do something unrelated that changes the distribution of fire sizes. Whether the invariance assumption is true thus depends on linguistic facts or conventions that determine which implementations of the regime we count as valid. This has long been appreciated, most clearly in the potential outcomes literature, where it appears as the 'no multiple versions of treatment' part of the stable unit treatment value assumption ([Rubin, 1980](https://doi.org/10.2307/2287653); [Rubin, 1986](https://doi.org/10.1080/01621459.1986.10478355)) and, more recently, in the discussion of well-defined interventions and treatment versions ([Hernán & Taubman, 2008](https://doi.org/10.1038/ijo.2008.82); [VanderWeele & Hernán, 2013](https://doi.org/10.1515/jci-2012-0002)). In the literature on DAGs, this issue shows up in the discussion of ambiguous interventions ([Spirtes & Scheines, 2004](https://doi.org/10.1086/425058)) and in the literature on causal abstraction ([Rubenstein et al., 2017](https://arxiv.org/abs/1707.00819); [Beckers & Halpern, 2019](https://doi.org/10.1609/aaai.v33i01.33012678)). In fact, these kinds of issues are inherent in any scientific pursuit that deals with conditional statements, that is, statements of the form "If  were true, then  would be true" ([Goodman, 1947](https://doi.org/10.2307/2019988); Lewis, 1973), see Appendix I.4 of [Jørgensen et al. (2025)](https://arxiv.org/abs/2501.19335) for a discussion of this.

The linguistic ambiguities can often be reduced by being more precise. Instead of saying that we send half the firefighters in response to a given fire size (which is just a description of how the conditional distribution is supposed to change), we could be much more precise about how we envision this change of policy to be implemented. For example, we could specify that every station keeps its vehicles and, for every alarm, dispatches the same trucks as before with half the crew on each; and that no changes will be made to the personnel at the stations, with the selection of dispatched crew determined by coin flips.

Despite these precisifications, it is never possible to totally eliminate ambiguities in language, and it seems unlikely that the philosophy of conditionals will soon be settled in a way that precisely tells us when a physical thing that happens counts as an implementation of a regime that is described in natural language. Since notions of causality and conditionals are tightly connected, I don't think issues of conditionals should be entirely ignored by people studying causality, but if we use causal models to encode assumptions about specific regimes, then it seems that we can get a lot of mileage out of precisifications without settling the deeper issues.

# Causal models as general-purpose descriptions of systems

I think it is possible to delineate another culture of causal research, most clearly exemplified by causal discovery and causal representation learning. Here the aim is to recover from data "the underlying causal structure" of the system ([Glymour et al., 2019](https://doi.org/10.3389/fgene.2019.00524)), or a representation "exposing this unknown causal structure (e.g., which variables describe the system, and their relations)", so that the learned model "allows to model distribution shifts through the notion of interventions" in general ([Schölkopf et al., 2021](https://doi.org/10.1109/JPROC.2021.3058954)).

In the preceding section, the domain of  was just two elements,  and . If we want to add a third element  to the domain, which, say, halves the crew using a particular protocol, that constitutes an extra assumption.

In causal discovery and causal representation learning, one rarely encounters causal models with explicit regime indicators. Rather, it is in effect assumed that every node has its own regime indicator, and the values of the regime indicators are identified with the conditional distributions that they impose on the variables, see Figure 3. There cannot be two different versions of halving the crew for a given fire size: in the framework of causal Bayesian networks, there is only one such (soft) intervention.

![Figure 3](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795469994/lexical_client_uploads/crgvsdqaevifscpghlzv.png)

*Figure 3: The graph of Figure 1 with a regime node for every variable, as is in effect assumed when a DAG is read as a Pearlian causal Bayesian network model.*

Prima facie, if causal models are taken to have regime indicators at every node, and these regimes are described purely by the (conditional) distribution that they impose on intervened variables, then it seems unlikely that a causal model could ever be an appropriate description of any system at all. For example, we may think that the causal model implies that the conditional distribution of damages given fire size and firefighters should be the same regardless of whether the fire arose naturally or by intervention. That seems unlikely. How might someone go about changing the mechanism that governs fire sizes? There are many possibilities, for example:

1. We could change the material of the houses, building them of straw rather than bricks.
2. We could disable the smoke alarms, causing the fires to reach a greater extent before firefighters are notified.

Assume that both of these modifications of the mechanism that governs fire size induce the same marginal distribution of fire sizes. Then the causal model must treat them as the same intervention. But these two actions are unlikely to induce the same (marginal and conditional) distribution on damages, and therefore one of them must disagree with the model prediction. For example, replacing the bricks with straw lowers the property value and therefore the expected damages given fire size, which is not necessarily the case for disabling smoke alarms. Here one might object that replacing bricks with straw is not an intervention on fire size since it also modifies the mechanism that governs the conditional distribution of damages given fire size and firefighters. As explained by [Jørgensen et al. (2025)](https://arxiv.org/abs/2501.19335), this is a dangerous move, which risks making the causal model unfalsifiable: if we count something as a valid intervention only if it does not change the conditional distribution of non-intervened nodes, then every causal model is correct (as a matter of pure logic). If causal models are supposed to be general purpose, then it seems like we need a general-purpose account of what actions we should regard as interventions. This is the project we try to undertake in [Jørgensen et al. (2025)](https://arxiv.org/abs/2501.19335), with very limited success, and I believe that a satisfying account of this will take us so far away from causal Bayesian networks as to make the formalism unrecognizable. Since no satisfying account currently exists, current work on general-purpose causal models relies critically on the folk science of interpreting physical actions as interventions.

The problem discussed here is not unique to general-purpose causal models. As we saw, it arises even when there are a small number of regimes that are described in words. A general-purpose model faces the issue for every intervention at once with no natural language descriptions. The difference between the two uses is therefore one of scale: with a handful of regimes we can precisify them one by one, whereas a general-purpose model needs to rely on general principles to determine which actions count as which intervention. We have no theory of what these general principles might be.

There is an AI safety agenda that tries to use causal models to study the incentives of AI agents ([Everitt et al., 2019](https://arxiv.org/abs/1902.09980); [Everitt et al., 2021](https://doi.org/10.1609/aaai.v35i13.17368); [Hammond et al., 2023](https://doi.org/10.1016/j.artint.2023.103919); [Kenton et al., 2023](https://doi.org/10.1016/j.artint.2023.103963); [Richens & Everitt, 2024](https://arxiv.org/abs/2402.10877); [Jørgensen et al., 2026](https://proceedings.mlr.press/v323/jorgensen26a.html)). Because general-purpose causal models rely so critically on folk science / convention, it is in my opinion difficult to imagine that this agenda could ever provide high-assurance guarantees – though this does not rule out that causal models could be useful for reasoning about incentives in a way that beats common sense. More recently, Bengio's Scientist AI ([Bengio et al., 2026](https://arxiv.org/abs/2606.29657)) is built upon a formalism of general-purpose causal models. There, the authors note that "Given the expressivity of our model, we expect to ultimately need a formalism that better handles constraints and abstraction [...], but this is presently out of scope". I do not presently understand Bengio's Scientist AI well enough to say how badly it inherits the limitations of causal models, but I hope that the research program does not critically depend on a better formalization of causality, since this may turn out to be a research program of similar difficulty to alignment itself.

# References

Beckers, S., & Halpern, J. Y. (2019). Abstracting causal models. *Proceedings of the AAAI Conference on Artificial Intelligence*, 33(01), 2678–2685.

Bengio, Y., Richardson, O., Gavenčiak, T., Cohen, M., Svarc, R., Fornasiere, D., Gendron, G., Hyland, D., Kamanda, A., Oberman, A., Ward, F. R., Gavenčiak, A., Slosser, J. L., Mai, V., Serban, I., & Ghosn, J. (2026). Safety from honesty in a disinterested AI predictor. *arXiv:2606.29657*.

Dawid, A. P. (2015). Statistical causality from a decision-theoretic perspective. *Annual Review of Statistics and Its Application*, 2, 273–303.

Dawid, A. P. (2021). Decision-theoretic foundations for statistical causality. *Journal of Causal Inference*, 9(1), 39–77.

Everitt, T., Ortega, P. A., Barnes, E., & Legg, S. (2019). Understanding agent incentives using causal influence diagrams. Part I: Single action settings. *arXiv:1902.09980*.

Everitt, T., Carey, R., Langlois, E. D., Ortega, P. A., & Legg, S. (2021). Agent incentives: A causal perspective. *Proceedings of the AAAI Conference on Artificial Intelligence*, 35(13), 11487–11495.

Glymour, C., Zhang, K., & Spirtes, P. (2019). Review of causal discovery methods based on graphical models. *Frontiers in Genetics*, 10, 524.

Goodman, N. (1947). The problem of counterfactual conditionals. *The Journal of Philosophy*, 44(5), 113–128.

Hammond, L., Fox, J., Everitt, T., Carey, R., Abate, A., & Wooldridge, M. (2023). Reasoning about causality in games. *Artificial Intelligence*, 320, 103919.

Hernán, M. A., & Taubman, S. L. (2008). Does obesity shorten life? The importance of well-defined interventions to answer causal questions. *International Journal of Obesity*, 32, S8–S14.

Jørgensen, F. H., Gresele, L., & Weichwald, S. (2025). What is causal about causal models and representations? *arXiv:2501.19335*.

Jørgensen, F. H., Weichwald, S., & Hammond, L. (2026). Causal foundations of collective agency. *Proceedings of the Fifth Conference on Causal Learning and Reasoning (CLeaR), PMLR*, 323, 1140–1170.

Kenton, Z., Kumar, R., Farquhar, S., Richens, J., MacDermott, M., & Everitt, T. (2023). Discovering agents. *Artificial Intelligence*, 322, 103963.

Lewis, D. (1973). *Counterfactuals*. Blackwell.

Open Learning Initiative. (n.d.). Causation and lurking variables. In *Concepts in Statistics*. Lumen Learning. Adapted from Carnegie Mellon University, *Probability and Statistics*.

Richens, J., & Everitt, T. (2024). Robust agents learn causal world models. *The Twelfth International Conference on Learning Representations (ICLR)*.

Rubenstein, P. K., Weichwald, S., Bongers, S., Mooij, J. M., Janzing, D., Grosse-Wentrup, M., & Schölkopf, B. (2017). Causal consistency of structural equation models. *Proceedings of the 33rd Conference on Uncertainty in Artificial Intelligence (UAI)*.

Rubin, D. B. (1980). Randomization analysis of experimental data: The Fisher randomization test comment. *Journal of the American Statistical Association*, 75(371), 591–593.

Rubin, D. B. (1986). Comment: Which ifs have causal answers. *Journal of the American Statistical Association*, 81(396), 961–962.

Schölkopf, B., Locatello, F., Bauer, S., Ke, N. R., Kalchbrenner, N., Goyal, A., & Bengio, Y. (2021). Toward causal representation learning. *Proceedings of the IEEE*, 109(5), 612–634.

Spirtes, P., & Scheines, R. (2004). Causal inference of ambiguous manipulations. *Philosophy of Science*, 71(5), 833–845.

VanderWeele, T. J., & Hernán, M. A. (2013). Causal inference under multiple versions of treatment. *Journal of Causal Inference*, 1(1), 1–20.

1. **[^](https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is#fnref-JNyfefZ9xEJJAFx6L-1)**

   The firefighter–damage pairing is not original to me; it occurs in teaching material, see for example [Open Learning Initiative (n.d.)](https://courses.lumenlearning.com/suny-wmopen-concepts-statistics/chapter/causation-and-lurking-variables-1-of-2/).
2. **[^](https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is#fnref-JNyfefZ9xEJJAFx6L-2)**

   Given that numbers can be odd, feel free to worry about what this assumption implies about the physical integrity of firefighters. Maybe just imagine that  is continuous.

  
  
[Discuss](https://www.lesswrong.com/posts/gqa7aTPom56HvtfnB/two-cultures-of-causal-modeling-and-why-one-of-them-is#comments)
