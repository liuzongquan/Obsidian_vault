---
title: "\"How many months are Chinese models behind\" is the wrong question for pacing"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-12-01T21:05:13+08:00"
link: "https://www.lesswrong.com/posts/h8oLrKzAuqKyzQntx/how-many-months-are-chinese-models-behind-is-the-wrong"
tags: ["中美模型差距", "蒸馏", "AI减速"]
---

# "How many months are Chinese models behind" is the wrong question for pacing

LessWrong文章认为关键问题并非中国模型落后几个月，而是美国减速后中美差距如何变化，重点关注蒸馏。

[阅读原文](https://www.lesswrong.com/posts/h8oLrKzAuqKyzQntx/how-many-months-are-chinese-models-behind-is-the-wrong)

## 内容

[Recent](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the) [updates](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) suggest that timelines might be shorter than previously thought, which makes it much more important to focus on work that improves the [chances](https://darioamodei.com/post/we-must-pace-the-frontier) of [pacing](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), so we have more time for safety and security work. In a scenario where no deal can be reached with China, we still want pacing to happen between US companies, the "[Domestic-first Plan A](https://ai-2040.com/supplements/comparing-possible-plans#classifying-trajectories-into-plans:~:text=Domestic%2Dfirst%20Plan%20A)." A key question is whether adversaries are able to catch up during pacing. So, the most important question is not "How many months are Chinese models behind?" but "What would the US-China gap look like if we slowed down?"

There are two components contributing to Chinese model capabilities: ****Homegrown capabilities**** (domestic compute, talent, and data) and ****US-derived capabilities**** (smuggled compute, distillation from US models, bought RL environments, espionage/returnees, and uplift through US models).

Of all US-derived capabilities, we think distillation deserves particular attention, because of its plausibly significant influence on Chinese model capabilities in relation to how fixable it is.

### Distillation matters during pacing

Industrial-scale distillation allows China to narrow the gap to the US. Without robust distillation defenses, this means that during pacing China could distill frontier models and use the capabilities of their distilled models for speeding up their model development. If US labs slow down while distillation remains possible, Chinese labs could distill the public frontier, narrow the gap, and weaken the political case for domestic pacing. Preventing distillation widens the starting buffer and slows China's effective catch-up rate once the US paces.

Here is a list of the main US-derived capability channels and our guesses for (1) how much they have mattered so far for China to catch up and (2) how fixable they are.

|  |  |  |  |
| --- | --- | --- | --- |
| ****Channel**** | ****Mattered so far**** | ****Fixable**** | ****Fixable by whom**** |
| Distillation | High | High | Model providers |
| Smuggled & remote compute | High | Medium | Government enforcement |
| Frontier models for uplift | Low to medium (growing) | Unclear | Model providers |
| US RL environments | Unclear | Medium | Vendors, export rules |
| Espionage & returnees | Unclear | Low | AI labs, government |
| Stealing weights & algorithmic secrets | No public evidence yet | Medium | Model providers |

**Model providers: frontier labs, hyperscalers, neoclouds**

There are a few estimates on how much distillation affects the gap between the US and China:

* [IFP has](https://ifp.org/how-to-increase-americas-ai-lead-over-china/) a full analysis of how much further behind China would be if they weren't able to distill and didn't have access to US compute. They estimate that the gap would grow from 6 to 13 months just from cutting off distillation. The model is simple, but provides a helpful intuition.
* [The Information reports](https://www.theinformation.com/articles/chinese-ai-firms-confront-dire-future-u-s-tightens-access-chips-tokens) on how anti-distillation efforts are changing the landscape for Chinese AI labs, with the estimate that stopping distillation would increase the gap from 6 to 9 months.
* [Dean Ball assumes](https://x.com/deanwball/status/2111807534940185051) distillation explains about 50% of the reason China was able to catch up.
* [Epoch hypothesizes](https://epoch.ai/gradient-updates/keeping-up-with-the-gpts) about how China kept up so far given that they lack compute, and lands on distillation being the most likely driver of Chinese model capabilities.

Why does distillation help so much? RL requires many many compute intensive rollouts in many costly environments; a distiller skips the RL compute cost and trains directly on the teacher's samples. [DeepSeek found](https://arxiv.org/abs/2501.12948) that distilling R1's reasoning into smaller models outperformed running large-scale RL on those small models. [Anthropic reported](https://www.anthropic.com/news/distillation-defenses) that a model distilled on full Claude reasoning transcripts reached 80.4% on SWE-bench Verified, compared to 71.8% on summarized transcripts. OpenAI has [similar findings](https://openai.com/index/combatting-adversarial-distillation/).

So stopping distillation and restricting compute access are two big levers. It has been known [for a while now](https://www.governance.ai/analysis/computing-power-and-the-governance-of-ai) that it is important to govern compute well. However, distillation has gotten much less focus for its role in driving Chinese capabilities.

### How to mitigate distillation

Distillation is most effective if the student model has access to the logits of the teacher. In the absence of logits, using [reasoning traces gives significantly more uplift](https://openai.com/index/combatting-adversarial-distillation/) than using only the reasoning summary and final answer. However, even when reasoning traces are hidden, developers can still improve performance by [reconstructing proxies](https://arxiv.org/abs/2603.07267v2) of the reasoning from final answers or using a frontier model to [critique the student's outputs](https://arxiv.org/abs/2506.03295).

There are currently multiple layers of anti-distillation defenses:

1. Train models to refuse reasoning extraction attacks.
2. Add classifiers to block reasoning extraction attacks (e.g., probes, detection layers, and regex matching of model outputs and raw reasoning).
3. Add API-level defense to break specific attacks such as the reasoning replay attack or compaction smuggling attack.
4. [Ban accounts that likely belong to distillers](https://news.ycombinator.com/item?id=50630809) or model resellers that capture data for distillation.
5. Poison extracted data (e.g., [by injecting fake tool calls](https://alex000kim.com/posts/2026-03-31-claude-code-source-leak/)) or other perturbations aimed at accounts running industrial scale reasoning extraction attacks. We think this is pretty effective because you still charge for the traffic, but your adversary does not get usable data. An attacker is forced to scan and clean the data (if possible), making distillation campaigns much more expensive.

Refusal training and poisoning mainly cover reasoning trace extraction. If distillers fall back to answer-only methods or model-as-a-critic setups, distillation becomes more expensive and account bans and [knowing which customer to trust](https://www.anthropic.com/threat-intelligence-report-september-2026#:~:text=AI%20supply%20chain%20as%20target%2C%20loot%2C%20and%20attack%20compute) matter more. Reaction time matters too, since in the past, [distillation campaigns](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) took around 24h to fully switch attention to a newly released model.

### Distillation breaks at the weakest link

[Anthropic](https://www.anthropic.com/news/distillation-defenses) and [OpenAI](https://openai.com/index/combatting-adversarial-distillation/) significantly improved their defenses against distillation, [though hyperscalers lag behind in updating their security stack](https://stolen-thoughts.com/stolen_thoughts_update.pdf).

Which factors make it hard to defend against distillation across all endpoints?

1. The incentives are mixed. AI labs don't want other labs to catch up if it means losing future revenue. However, specifically Anthropic also told investors that ToS and policy violations accounted for [5-7% of its revenue](https://simonwillison.net/2026/Oct/15/anthropic-tells-investors/) in 2026 until Sep 30. It is unclear how much of this is distillation, though it is likely the largest revenue driver among violations. Assuming distillation makes up around 70% of that implies distillation revenue was $1.4B for Anthropic alone in Q1-Q3 (70% of ~6% of $33B). Other frontier labs presumably also had significant revenue from distillation but there are no public numbers.
2. Third-party model providers only resell the model access and hence do not directly suffer from more competition between labs. In fact, they often host various competing models, so in a sense they are indifferent by default.
3. Competition across frontier labs creates an ecosystem-level weakest link. Even if one frontier lab locks down its own API and third-party hosts, distillers can pivot to the 2nd or 3rd best US frontier lab with looser safeguards. Because training a strong student only requires one near-frontier teacher, the entire ecosystem's anti-distillation defense is only as strong as the least-protected frontier lab.

### Uplift also plays an important role

Beyond distillation, a new addition to the equation of Chinese labs' ability to catch up with US models is uplift. Using frontier models to accelerate AI development is the bread and butter of recent timeline updates because models have [become really good at it](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#executive-summary). Chinese labs face specific technical challenges with trying to catch up and would benefit a lot from having stronger AI uplift.

Can it be fixed? Frontier labs are [aware of this](https://www.anthropic.com/threat-intelligence-report-september-2026#illicit-distillation-sep-26:~:text=Beyond%20distillation%2C%20Alibaba%20also%20used%20Claude%20to%20advance%20its%20AI%20R%26D%20efforts) and specifically [Fable 5 was developed](https://assets.claude.com/d00db56fa754a1b115b6dd7cb2e3c342ee809620.pdf#page=13) with the goal to not perform better in LLM research ability. This [angers](https://x.com/RealAstropulse/status/2126119408997466389) some [users](https://x.com/skirano/status/2125371115979641188) who want to do harmless AI R&D. Doing programs like [Rosalind](https://openai.com/rosalind/) for AI R&D could be a plausible solution, though it also runs the risk of diffusing to other frontier labs, which [Anthropic, for example, wants to avoid](https://www.wired.com/story/anthropic-revokes-openais-access-to-claude/).

Another side to the story is Chinese labs' ability to get [AI uplift from their own models](https://x.com/w01fe/status/2124701053665083424). Once they arrive at a powerful model that is able to help them with AI R&D, it might change China's dependence on US-derived capabilities.

### What needs to happen

If we want domestic pacing to succeed, anti-distillation and uplift defenses probably can't stay scattered across individual labs and third-party hosts:

* Frontier labs should keep a tighter leash on [third-party model providers](https://stolen-thoughts.com/stolen_thoughts_update.pdf) to avoid gaps in security parity and ensure timely propagation of improved safeguards.
* More independent red-teaming and shared standards are needed across all frontier labs and third-party hosts, ideally with some threat intelligence sharing so that accounts banned on one host get flagged on others.
* On the policy side, enforcing distillation and compute controls (like the [BLADE](https://www.hagerty.senate.gov/press-releases/2026/08/05/hagerty-colleagues-introduce-the-blocking-large-scale-adversarial-distillation-efforts-blade-act/) Act, [Chip Security Act](https://www.congress.gov/bill/119th-congress/house-bill/3447), [Remote Access Security Act](https://www.congress.gov/bill/119th-congress/house-bill/2683)) remains valuable, and it is worth considering whether selling frontier RL environments to Chinese labs should be treated similarly.

It is also worth noting that closing distillation likely shifts adversary effort to other channels. Improving anti-distillation efforts won't stop Chinese labs' desire to race towards the frontier and, if distillation ceases to be viable, they likely put more focus on their homegrown capabilities. Depending on how desperately they want to catch up, they might focus a lot more on efforts like exfiltrating model weights and cyber-espionage, or access to smuggled or remote cloud compute. Therefore, anti-distillation defenses need to be paired with efforts to improve (model-weight) security and compute controls.

### Some uncertainties

1. It is unclear how much reasoning data is required to catch up. Chinese labs are working hard to get the most value out of data extracted from Claude and other US models. It might be the case that labs only require a small, difficult-to-catch amount of data to significantly accelerate their AI R&D, e.g., combined with methods like [on-policy self-distillation](https://arxiv.org/abs/2601.18734) or methods that use frontier models as a critic.
2. What are the true capabilities of Chinese models? We are [near certain that Kimi K3.1 was trained on benchmark tasks](https://r40.org/papers/kimi_k31_benchmark_audit.pdf) to inflate benchmark scores and skew the public perception of their model capabilities. Furthermore, there are rumors of [aggressive paid influencer campaigns](https://x.com/Elshayib/status/2113710752741892476) to push the narrative that Moonshot has caught up with the frontier. Despite this, we are also uncertain whether and how much US labs inflate benchmarks scores.
3. How much do [RL environments being sold to Chinese labs](https://www.chinatalk.media/p/the-us-is-selling-rl-environments) matter? Chinese labs are spending [at least $500M](https://www.forbes.com/sites/annatong/2026/08/05/silicon-valleys-other-china-problem-its-training-their-ai/) on them, and [Mercor planning to expand to Asia](https://www.theinformation.com/articles/mercor-plans-asia-expansion-demand-ai-training-data-grows) certainly indicates that there is demand.
4. Can we actually stop [uplift from frontier models for model development](https://x.com/edwinarbus/status/2126507795642187855), and how much uplift can you get from current-day models?
5. How much difference does it make if a Chinese lab can only distill from the 2nd or 3rd best model?
6. How much are China's homegrown capabilities changing next year? Even though the compute gap between the US and China [likely remains](https://epoch.ai/gradient-updates/why-china-isnt-about-to-leap-ahead-of-the-west-on-compute), other factors outside of the US's control might change the strategic picture. At what point is China's AI development far enough that AI R&D is fully decoupled from US-derived capabilities and competitive enough to start RSI themselves?
7. Is widening the gap actually good for international coordination? One concern is that China is more likely to agree to mutual pacing if it sees itself near AI capability parity, and may refuse any deal that locks in a US lead. Ultimately, there is [a need for an international agreement](https://www.dwarkesh.com/i/226789196/01346-the-adversarial-stance-on-china-is-dangerous) and domestic pacing likely cannot hold forever. We are uncertain about this, though. However, in the near term domestic pacing looks more achievable than a US-China deal, and we think preventing easy catch-up via distillation makes domestic pacing more sustainable.

### Final thoughts

The gap between US and Chinese frontier models is not a fixed number of months to passively measure, but partly a function of how much US capability leaks to China. Right now, anti-distillation and uplift defenses remain scattered and break at the weakest link. Closing the remaining gaps will neither halt China's homegrown progress nor will it make domestic pacing viable forever. However, it has the potential to stop a fast catch-up game and strengthens the case for US pacing.

  
  
[Discuss](https://www.lesswrong.com/posts/h8oLrKzAuqKyzQntx/how-many-months-are-chinese-models-behind-is-the-wrong#comments)
