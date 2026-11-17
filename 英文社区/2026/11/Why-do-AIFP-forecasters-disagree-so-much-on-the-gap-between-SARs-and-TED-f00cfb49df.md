---
title: "Why do AIFP forecasters disagree so much on the gap between SARs and TED-AIs?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-17T22:02:29+08:00"
link: "https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between"
tags: ["AIFP", "SAR", "METR报告"]
---

# Why do AIFP forecasters disagree so much on the gap between SARs and TED-AIs?

作者分析 AI 未来项目预测者在超人类 AI 研究者与 TED-AI 时间差上分歧的原因，涉及 METR 加速评估报告。

[阅读原文](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between)

## 内容

*Disclaimer: While I spent a lot of time carefully reading their work and checking my claims with an AI, this writing was not double-checked by anyone on the AIFP team.*

## Jaggedness, Takeoff Speeds, and Modeling Differences.

The AI Futures Project, the team behind AI 2027 and AI 2040, recently wrote [a report](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the) detailing how their timelines to superhuman AIs have shifted. This was prompted by [last week’s METR report](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/), which estimated[[1]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn43plrn4ip4i) that Anthropic’s AI models have been improving *twice as fast* as they were in previous years, according to an internal metric called the AECI.[[2]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnb3ce2ih50b) Because the report’s estimated rate of progress was several months ahead of many of the most bullish predictions, including those in AI 2027, it caught many people off guard.

But what are the AIFP forecasters predicting, exactly? As many have pointed out, the term “AGI” is pretty unspecific. [Toby Ord describes](https://www.tobyord.com/writing/broad-timelines) “AGI” like hiking through a cloud: it’s unclear where it begins or ends, but it’s helpful to say that at some point, people were definitely inside of one. However, it’s hard to predict the exact beginning of the cloud.

To get around these blurred edges, AIFP describes a few different milestones of AI progress: 

* **Superhuman AI Researcher (SAR):**According to the most recent timeline update, “[SAR is roughly the point at which a company would rather fire all their human researchers and rely solely on automated AI researchers than have a team of the best human researchers in the world with no AIs.](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the)” In other words, imagine a world where all the researchers at an AI company were as talented as the best researchers. In this world, SAR would be the point of AI-human parity:![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/wwncuxsvlj2ctibuob3y)

  [*Adapted from Ajeya Cotra*](https://www.planned-obsolescence.org/p/six-milestones-for-ai-automation)*. The lines don’t sum to 100% because humans and AIs are assumed to be complements, meaning they increase each other’s productivity in addition to adding their own value.*
* **Top-Expert-Dominating AI (TED-AI):** TED-AI is an AI that consistently performs at the level of (or higher than) the best human expert at almost every[[3]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn1jiqlk8fstd) white-collar task. In other words, it can consistently work at a high enough quality level that it can take the jobs of anyone who doesn’t need to work with their hands.

For the majority of people, the arrival of TED-AIs matters a lot more than SARs. As a fieldbuilder especially, it’s important for me to steer people towards jobs that I think will still exist in a year. Still, AIFP forecasters disagree a lot about the gap between TED-AIs and SARs:[[4]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fns7qv2kdeuod)

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/jspebc5lrcufop4afjrn)

[*Source: 2026 Quarter 3.5 Timelines Update*](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the)

Another way of putting this is that the most bearish authors of AI 2027 think that some jobs are *nearly half as likely to be automatable*[[5]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnh7gmuqb5xag)at the end of 2027 as Daniel does:

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/yqeuchejctodrig7don6)

[*Source: 2026 Quarter 3.5 Timelines Update*](https://blog.aifutures.org/p/q35-timelines-update-looks-like-the)

So how are the authors estimating the arrival of these various models? Well, for an AI to be good enough that the companies would rather fire all their top researchers than stop using their models, an AI needs to be able to complete every part of the AI R&D cycle. [Epoch’s O\*NET model](https://epoch.ai/gradient-updates/toward-an-onet-for-ai-rnd) is one attempt to look at the full research cycle:[[6]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn7f4deo0824x)

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/ddmiqfcsvf8jluoeg73s)

From among these tasks, it seems like models are [great at executing a well-specified experiment, but they struggle with anything requiring “research taste.”](https://www.anthropic.com/institute/recursive-self-improvement) The AI Futures Project describes “research taste” as “setting (good) research directions, selecting (good) experiments, and learning from experiments.” In other words, the arrival of SARs depends on how quickly AIs get good at the intuitive, thoughtful part of doing research. Right now, it looks like it’s improving: 

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/zxinveqqmc3qk4j9jv5w)

*Adapted from*[*Anthropic*](http://anthropic.com/institute/recursive-self-improvement)*. Data is selected from scenarios where a human was known to have made a weak judgment and is judged by another AI.*

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/bameklqmfujzjqt8c3jz)

*From*[*“TasteVal”*](https://pzeroresearch.com/work/tasteval/)*, an evaluation designed to measure research taste.*

Because AI R&D is so bottlenecked on research taste, attempting to extrapolate trends in research taste progress plays a major role in many versions of the AI Futures Model (AIFM). In the AIFM, the top AI models need to have research taste on par with the top human researchers to be considered SAR-level. AIFP measures research taste by using “standard deviations of AI company research taste ability”. The median AI company researcher has 0 SD, while the 99.9th percentile researcher (the level SARs need to be) has 3.09 SD:[[7]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn2kl8z1832y9)

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/i9stdi1fersusvaycrc7)

The arrival of SARs is estimated based on where research taste currently is and how quickly it seems to be improving. To estimate how fast research improves, AIFP uses a baseline estimate of “SD of research taste per year of 2025-pace AI progress,” (henceforth abbreviated as SD/y2025). If the models start out at -3 SD, and AI progress is a constant +3 SD/y2025, then they’ll hit SAR-level after about two years. If AI progress is twice as fast as it was in 2025, AIs will reach SAR-level in close to a year.[[8]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fndavlmxp90l5)

AIFP anchors the starting point for its research taste forecasts in a few ways. They do so by guessing what level of research taste an Automated Coder (AC)[[9]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnja5ybn548k) would have, then use their estimates of the rate of increase in research taste to predict the arrival of SAR. For Daniel, this is 0 SD, and for Eli, this is 0.5 SD. They also use a variety of methods to guess the current level of research taste current AI models have.

Estimating how much research taste improved throughout 2025 is confusing, and each forecaster has somewhat different methods for estimating these parameters. They might come up with estimates based on the rate of ML progress compared to humans in other domains, look at evals like [TasteVal](https://pzeroresearch.com/work/tasteval/), or use intuitive judgments based on their best understanding of how current models operate. Then, they define uncertainty ranges[[10]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnlol6occc4dp) for each of these parameters, which inform the probability distributions for these forecasts. 

So, through estimates of research taste acceleration (and other trend extrapolations), the AI Futures Model is born.

From this point, the forecasters take different approaches to creating “all-things-considered” forecasts for the arrival of SARs. Daniel Kokotajlo and Eli Lifland look at the filtered AI Futures Model, which uses a Monte Carlo simulation to predict the arrival of SARs under a wide range of assumptions and adjustments. From there, both authors make an “all-things-considered” estimate of the arrival of SARs, based on other arguments they find compelling.[[11]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn1jty1j7bjqw) Rather than taking the AI Futures Model as is, Romeo Dean builds an adjusted version of the model. Brendan Halstead takes a more minimalistic approach, largely ignoring the AI Futures Model and primarily extrapolating trends in the AECI. Lukas Finnveden claims to distrust the research taste estimates, so he predicts the arrival of SARs by extrapolating trends in the ECI and estimating how much researcher uplift comes from each ECI point.[[12]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnnhk0cjkwbcj) The result is a probability distribution estimating when SARs will arrive, from which each forecaster reports their median estimate.[[13]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn701k84hadff)

They also double-check this estimate by using a wide range of other methods. They extrapolate trends in how much faster frontier models speed up AI company employees, according to their self-reports. They extrapolate trends in which R&D tasks at Anthropic are getting automated. They look at how much R&D uplift increases with a 1-point increase in the ECI, and they use ECI projections to estimate when SARs are reached. The results of these methods somewhat vary, but most of them predict SARs in mid-to-late 2027.[[14]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnxado1ygzjne)

After the arrival of SARs, the forecasters have a wide range of ways to estimate the arrival of TED-AIs. In [the original AI Futures Model](https://www.aifuturesmodel.com/), TED-AIs are estimated to come at 7.5 SD,[[15]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fncgx6fchl31f) and many forecasters on the team use an adjustment of this number to make their predictions. **This shows one of the first reasons why their estimates of the SAR-TED-AI gap differ so much: they disagree about how quickly research taste is improving.**Even small differences, like [Daniel’s median estimate of 3 SD/y2025 and Eli’s median estimate of 2.3 SD/y2025](https://docs.google.com/document/d/1ru6Okbxb6XuH18Cz8439sdQJazMV39hNxsWDokh97r0/edit?tab=t.0#heading=h.9w7g17b3iid) lead to months of difference in the arrival of TED-AIs.

But beyond the rate of taste improvements, each forecaster has personalized ways of forecasting due to the “jaggedness” of AI capabilities. I like to think about jaggedness in Pokemon terms, because that’s the first place where I encountered jagged diagrams:

![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/foghl7q73hr1hynebibk)

Each Pokemon starts out with different levels of each stat.[[16]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnzikkhmbpi6o) When a Pokemon has an equal level of each stat, the shape of its chart forms a hexagon. But when it has a high level of some stats and lower levels of others, the shape appears much pointier. 

When an AI model has jagged capabilities, that means it’s much stronger in some domains than others. Current AI models are [extremely good at solving difficult math and physics problems](https://www.mindstudio.ai/blog/openai-ai-discoveries-math-physics-cs), but they’re [much worse in domains that involve real-world understanding and context](https://andonlabs.com/evals/vending-bench-2). This is largely because it’s easy to train models to perform better on tasks where a successful completion can be quickly verified.

When AIFP forecasters disagree about the arrival of TED-AIs, much of the reason is that they disagree about what capabilities will come with good research taste. In other words, some of them think AI capabilities are more “jagged” than others. Based on [their individual commentary at the end of their recent timeline update](https://blog.aifutures.org/i/224227629/overall-forecasts), we might roughly separate them into two camps: 

**The “High-Jaggedness” camp:**

Eli Lifland, Brendan Halstead, Thomas Larsen, and Romeo Dean explicitly record adjustments to the AI Futures Model to account for jaggedness, or their modeling assumptions and all-things-considered judgments differ in some way to account for it. In other words, they believe that the research-related capabilities might accelerate much faster than the remaining capabilities needed for TED-AI, so the standard “4.5 SD gap between SARs and TED-AIs” listed in the model is probably too small or inaccurate. 

To account for this, Eli multiplies the size of the 4.5 SD gap by 1.5x[[17]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnb2uyjkdy8qh) and makes an “all-things-considered judgment” that tries to account for a small number of tasks that could be unusually hard to automate.[[18]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnxk3ca25agti)

Romeo’s forecast is even more skeptical. He points out that the AI Futures Model contains no additional proxies for most of the capabilities needed for TED-AI, so he creates his own model.[[19]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnhgdi6djw2ni) This model adds an additional parameter: the multiplicative gap between the easiest and hardest tasks to automate. If the easiest task is 10x easier to automate than the hardest task, the value of this parameter is “10”. This, plus his “all-things-considered” judgment, gives him his final forecast.

Brendan only briefly mentions that he’s more convinced of jaggedness than he was in the past, before talking about why he’s updated to a much faster take-off speed: the METR report might indicate an increase in software progress than the AI Futures Model didn’t predict, which could be stronger evidence toward fast RSI.[[20]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnjn1lkp3li0d) In the [Q2.5 2026 Timelines Update](https://blog.aifutures.org/p/q25-2026-timelines-update-uplift), a forecast from three months ago, Brendan wrote about how unforeseen bottlenecks in the R&D process updates his all-things-considered judgment. It seems like he now puts less weight on this argument, even though he still considers it.[[21]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn5dp9dpvwjsb)

Thomas Larsen expresses concern that the unredacted evidence in the METR report alone is not enough to justify belief in strong R&D acceleration. He also notes that because lots of training seems to have shifted to RL (which is especially powerful at building capabilities on easy-to-verify tasks, such as the ones that comprise the AECI), we should be less confident that AI R&D is leading to additional algorithmic improvements, or that the same training methods will lead to broad capabilities.[[22]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn5sq1gwwctud) All things considered, he decides to trust METR’s analysis but take a “high-uncertainty, broader timelines” approach, ultimately choosing median estimates a little bit slower than AI 2027.

In the final report, Eli and Romeo each forecast a difference in medians between SARs and TED-AIs of about 13 months. Brendan’s gap is only 7 months because of his higher (implied) SD/y2025 parameter. Thomas’s gap is 5 months, but aside from his brief skepticism about algorithmic improvements, he doesn’t make any statements about TED-AI in particular.[[23]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnfhkcpllm5bd)

**The “TED-AI with Taste” camp:**

While Daniel Kokotajlo and Lukas Finnveden still seem to believe in jaggedness, they make fewer comments about it in their TED-AI forecasts.

In his statements, Daniel points out that Hugging Face, inside rumors, and OpenAI’s math achievements all seem to indicate capabilities accelerating faster than expected. He notes that people chronically underestimate the rate of AI capabilities improvements (which is an argument for shorter timelines), but he also feels hesitancy from the lack of available evidence in the METR report (which is an argument for uncertainty). Ultimately, he decides to stick with trendline extrapolations.[[24]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnldlbnmkic1)

As mentioned earlier, Lukas leans more heavily on lab employee software R&D uplift per ECI point, rather than “research taste,” to predict SARs. He makes no notes about jaggedness that would indicate an adjustment to the original model, instead stating that if SARs arrive soon, TED-AIs will likely follow quickly after.[[25]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnkc13hnpod6)

Overall, Daniel and Lukas estimate 4-month and 6-month gaps, respectively. 

## How can we evaluate jaggedness?

Here are some arguments we might consider when trying to estimate how jaggedness might affect our timelines to TED-AIs: 

**7.5 standard deviations of research taste is a LOT**

The best human AI researchers are incredibly smart and capable. Being able to reason about which ML experiments are worth pursuing, design those experiments quickly and cleverly, and interpret the results well involves a lot of difficult reasoning, intelligence, and intuition. Perhaps an AI might be able to get really good in this particular domain without gaining that many capabilities elsewhere, especially as it seems to be more verifiable than many other domains. Still, the AI Futures Model threshold for TED-AI is **2.5x larger** than the gap between the best researchers and the median researchers. That’s a lot! That’s so much! If you wanted to find a person on Earth who was 7.5 SD above the median in a normally distributed trait, it would take you 3,800 Earths, on average. It’s crazy to imagine that a model could become this good at reasoning without some skills transferring to other domains. 

**But jaggedness is still prevalent, and data bottlenecks are tricky.**

Maybe the previous argument has limited explanatory power, though. You could just as easily argue that advanced math requires strong reasoning abilities, and yet, [models that destroy the latest frontier math benchmark](https://epoch.ai/benchmarks/frontiermath-tier-4-v2?view=graph&tab=release-date) still can’t beat a good human at [Vending Bench](https://andonlabs.com/evals/vending-bench-2) or many of the Remote Labor Index tasks. There are also [decent reasons to believe a model could get really good at AI R&D without improving much at other skills, such as conceptual reasoning](https://blog.redwoodresearch.org/i/222284938/ai-r-and-d-and-takeover-rely-much-less-on-conceptual-reasoning).

Improving at many tasks also isn’t as straightforwardly easy as becoming more intelligent. Many people need real world feedback, input, and iteration to get good at certain tasks, so it’s possible that we’ll need more economic integration and data gathering before an AI model truly beats the top human expert at *every*task.[[26]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fn3wmr42stxd8)

This is [one story for how we get to a TED-AI or beyond](https://www.forethought.org/research/data-bottlenecks):[[27]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnk4be79ts9ai) our SARs develop a sample-efficient learning algorithm that’s as efficient (or more efficient) than humans, economic integration gives us more data on how to succeed at everything, and the AIs eventually gather enough context to create RL-environments good enough to train superhuman capabilities in many other domains. If this needs to happen to get TED-AI, it’s a pretty plausible reason why the gap might be a few months longer. 

Ultimately, though, it’s not obvious how we should predict AI improvements on the many hard-to-verify tasks necessary for TED-AI. After all, if they were easy to measure, they would be easy to verify!

*As I wrote this post, I updated my beliefs more toward Daniel’s views and away from most timelines longer than Eli’s. Examining the AIFP forecasts in more depth (and reading about*[*other trends sustaining AI progress*](https://benjamintodd.substack.com/p/the-case-for-agi-by-2030)*) made me realize that many*[[28]](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnircxsfwk1kq)*people either don’t have deeply principled objections to short AI timelines, or that their deeply principled objections are already built into the forecasts. Still, I’m uncertain about how to choose my favorite forecaster, aside from still being confused by Thomas’s TED-AI gap.*

*Thank you to*[*Eliana Du*](https://elianadu.substack.com/)*,*[*June Jimenez*](https://www.lesswrong.com/users/june-jimenez)*, and*[*Jason Chin*](https://substack.com/@jdogtohko999/notes) *for feedback on early drafts of this post!*

 

1. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref43plrn4ip4i)**

   This is METR’s median estimate. METR stated that they would not be surprised to learn of a true acceleration anywhere between 1.3x and 3x. They also chose to fit a one-time acceleration to the curve because it fit cleanly and matched the redacted evidence well, although many people may reasonably disagree with this fit based on priors.
2. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefb3ce2ih50b)**

   The Epoch Capabilities Index (ECI) is especially confusing to interpret, as it’s a composite of many smaller benchmarks that saturate as AI progress continues. Its main design feature is that a 10-point jump anywhere along the scale is theoretically supposed to be an equally impressive jump in capability, regardless of where this jump occurs (although this doesn’t mean that all jumps in capabilities are equally helpful). In other words, going from 130 to 140 on the ECI is just as impressive as going from 170 to 180. It helps to think about it as a model’s “IQ”: it’s a single number that compresses a broad range of general information about capabilities, making it helpful for comparisons, but it misses some nuance about how capabilities may differ drastically across models. The AECI is just Anthropic’s internal version of the same index, which uses a different range of benchmarks.   
     
   The original math for the index came from trying to compare students who take tests of different difficulties. The scores are determined mathematically based on direct statistical relationships between pieces of data and overlaps in progress across tests, rather than specific researcher cherry-picking or vibes. The trend lines are fitted to these scores.  
     
   The main thing that the ECI gives you is the ability to see if progress is continuing at the same rate, speeding up, or plateauing, even while individual benchmarks saturate. If the ECI was progressing by 15 points a year in previous years but is now increasing at 30 points per year, that means that rate of AI progress on the ECI’s benchmarks has doubled.
3. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref1jiqlk8fstd)**

   The AI Futures Model defines TED-AI as being able to complete 95% of remote-work jobs, end-to-end, with enough resources and three months to prepare.
4. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefs7qv2kdeuod)**

   The bars in this chart are the differences in median timelines to the arrival of SARs vs TED-AIs, respectively. However, Lukas Finnveden points out that this is different from the median gap length between SARs and TED-AIs, and it likely overstates it. For an easy explainer, check out [this Claude artifact](https://claude.ai/artifact/ESgamt37pRxtYKzMu6CQ6H), but I’ll try my best to say why.  
     
   The reason for this is mathematical: the medians don’t add. The median time to TED-AIs should be greater than the median time to SAR + the median estimated SAR-TED-AI gap. If SARs arrive twice as fast as expected but the gap is twice as long as expected, then TED-AIs end up delayed. For example, imagine that you expected SARs in 6 months and a 6-month SAR-TED-AI gap, leading to an overall 12-month gap between now and TED-AI. Early SARs would mean SARs in 3 months, and a large gap would mean a 12-month gap, meaning that TED-AIs arrive in 15 months.  
     
   In other words, median(TED-AI) > median(SAR) + median(gap). This can be rewritten as median(TED-AI) − median(SAR) > median(gap), or (difference in medians) > median(gap).
5. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefh7gmuqb5xag)**

   This does not necessarily mean that these roles *will*be automated at this time. Adoption rates of new technologies are [famously](https://www.youtube.com/watch?v=GT_sXIUJPUo) [slow](https://knightcolumbia.org/content/ai-as-normal-technology).
6. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref7f4deo0824x)**

   In [the companion doc](https://docs.google.com/document/d/1mDZyulXNojM5uAna-HzSeAEnE0tUNqNOTmBCfPx_M78/edit?tab=t.1vmae3wc1s25#heading=h.7wvqnm3lxi7x), this research cycle model is broken down into a list of 60+ tasks.
7. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref2kl8z1832y9)**

   The attached graph is supposed to represent a lognormal distribution of AI researcher taste. In [the original AI Futures Model](https://www.aifuturesmodel.com/), they explain this decision: “We choose a lognormal distribution because based on surveys of and discussions with frontier AI researchers, it seems likely that the top few percent of researchers provide much more value via research taste than typical researchers. Additionally, analogous quantities like scientific citation counts or startup success are often empirically lognormal.”
8. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefdavlmxp90l5)**

   2 y2025 \* 3 SD/y2025 = 6 SD  
   -3 SD + 6 SD = 3 SD, which is about SAR-level.
9. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefja5ybn548k)**

   Automated Coder is the level of AI capabilities needed for an AI to do all of the coding for an AI lab reliably.
10. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnreflol6occc4dp)**

    Usually, these ranges are quite wide ([Eli’s range is [0.8, 6.6]](https://docs.google.com/document/d/1ru6Okbxb6XuH18Cz8439sdQJazMV39hNxsWDokh97r0/edit?tab=t.0#heading=h.9w7g17b3iid)). These estimation methods are not concrete enough to give smaller ranges, which is a major reason why AI timelines end up being so broad.
11. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref1jty1j7bjqw)**

    More info on all of these methods later.
12. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefnhk0cjkwbcj)**

    I don’t think self-reported employee uplift is especially reliable. [Past studies have found that software engineers often overestimate the amount of uplift they get from AI](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/#motivation). Still, the AI Futures team has long expressed that an accurate number here would likely be more meaningful than their research taste estimates, as it’s grounded in something more concrete than their research taste estimates.   
      
    Even if lab employees overestimate their total uplift, they might still have good reason to believe it’s increasing over time, so this trend may still be meaningful. And even if an employee is not very sensitive to a difference between a 15x multiplier and a 20x multiplier, the scale we’re working on should mean this doesn’t matter much.
13. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref701k84hadff)**

    “50% chance of SARs being reached by (date)”
14. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefxado1ygzjne)**

    Many of these indicators seem to point in the same direction. In [the Q2.5 2026 timelines update](https://blog.aifutures.org/p/q25-2026-timelines-update-uplift), Daniel writes, 

    > “I’m struck by the fact that all three AC extrapolation methods gave basically the same answer, independently:
    >
    > ![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/yismdhpygbmkc9oosu9p)
    >
    > I didn’t do the math in my head, I just made guesses about the parameters and then we calculated the results. I think this is some reason to be somewhat more confident in these predictions.”
15. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefcgx6fchl31f)**

    In other words, imagine the skill gap between the best human researcher and the median researcher at an AI company. Imagine multiplying that skill gap by 2.5. This is the level of research taste an AI model is assumed to have when it’s capable of automating all other human jobs.
16. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefzikkhmbpi6o)**

    This same hexagonal chart could be represented like this:   
    ![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/aaej1f0vqgatxwrkhmml)
17. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefb2uyjkdy8qh)**

    As far as I can tell, there is no deeply principled reason for 1.5x specifically, other than Eli’s perception of jaggedness. I believe this parameter is also one of the parameters varied in the Monte Carlo simulation.
18. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefxk3ca25agti)**

    Eli writes, 

    > “This (estimation method) resulted in a SAR median of March 2027, and a TED-AI median of November 2027 (February 2028 with a 1.5x larger SAR→TED-AI gap to take into account increased jaggedness).” 

    Eli also considers the idea that taste is more complicated than a single number and will take longer than expected, but thinks that these heuristics have a poor track record: 

    > “Maybe things are more complicated, and there are key aspects of taste that lag way behind others, or there are other key skills in AI development that will lag behind research taste (e.g., running large projects for long periods of time). I don’t think these sorts of intuitions have performed that well for me in the past, though. They probably would have predicted that math would be harder to automate than it actually was, for example.”
19. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefhgdi6djw2ni)**

    Romeo creates a chart displaying the differences between the AI Futures Model and his variations, but notes that he thinks the TED-AI estimation range probably overestimates the gap.

    ![](https://res.cloudinary.com/cea/image/upload/f_auto,q_auto/v1/mirroredImages/aysFhoz6D6qfAbG7k/z6hnsal6rhftps0vcpd9)
20. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefjn1lkp3li0d)**

    Brendan:

    > “An update towards larger distance in ECI space between SAR and TED-AI (since SAR being near implies greater jaggedness) with an update towards faster, more explosive takeoff, based on the unexplained non-AI-derived speedup METR describes.

    > This likely indicates an acceleration in software progress that the AIFM (and most Jones-style models of software R&D) would not have predicted. This is the second time this has happened, the first being reasoning models.”
21. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref5dp9dpvwjsb)**

    Brendan (Q2.5): 

    > “I also want to account for unknown serial bottlenecks that an idealized mathematical model like ours might not include (after all, in real life AI R&D has many more steps and interacting stages than are present in our model). I think this should mostly affect very short takeoffs, so with 25% probability, each rollout’s takeoff length is floored at 6 months.”
22. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref5sq1gwwctud)**

    Thomas: 

    > “One load-bearing subclaim of the METR report, for which the supporting evidence isn’t public, is that the observed AECI trend shift is: (i) currently 80% downstream of AI uplift, and (ii) not largely downstream of AI uplift earlier in the year (despite the graph appearing to have a one-time change in slope).

    > The AECI data is an aggregate of benchmark scores. I think there are other explanations for a rapid increase in benchmark scores besides large AI acceleration. For example, I think this is a plausible explanation of the AECI acceleration. (The AECI acceleration is downstream of shifting compute to RL, which more directly increases benchmark scores than pretraining improvements.)”
23. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnreffhkcpllm5bd)**

    I don’t really understand why Thomas’s gap is so small, and the recent update gives little insight into what model he’s using. Given his statements on jaggedness, what his median SAR date implies about takeoff speeds, and general reasons why the SAR-TED-AI gap should be larger, it seems like his median TED-AI date should be later. I would be curious to learn more about his specific timelines model, as I didn’t find anything on it.
24. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefldlbnmkic1)**

    Daniel: 

    > “In the Q2.5 timelines update written mid-August, I said my 50% mark for AC was December 2027 and my 50% mark for SAR was December 2028. Since then various pieces of evidence have appeared and weighed on my mind, including industry insider rumors, public statements by AI companies, the mathopocalypse, and even the Hugging Face incident which was an example of AIs doing research projects end-to-end. The biggest single piece of evidence, however, is this METR report. I still don’t trust it completely, of course, and so I still have substantial credence that things will turn out to take longer than the models and trendlines naively imply for one reason or another. But on the other hand, it’s also scarily plausible that things will go even faster than the models or trendlines naively imply, for several reasons. For example, humans in general might have a bias towards underestimating AI capabilities progress – this certainly seems true outside the AI industry, but even within the AI industry it seems more have underestimated it than overestimated it historically. Unless this bias somehow doesn’t apply to Anthropic or METR today, then, it seems we should try to correct for it, but that would mean SAR is happening this winter!?!? At any rate, mashing together all these factors, it seems to me that I should roughly go with what the naive extrapolations and models say – so, let’s say May 2027 for SAR median, i.e., 50% chance of SAR by May 2027.”
25. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefkc13hnpod6)**

    This is in line with general predictions about high levels of AI R&D capabilities improvements.
26. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnref3wmr42stxd8)**

    I would be very surprised if there was any task that a human could learn that an AI could never, though.
27. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefk4be79ts9ai)**

    Tom Davidson: 

    > “But the plan isn’t to use today’s AI algorithms. The plan is to do a software intelligence explosion inside a data centre, where AI becomes superintelligent at AI research — and have that AI produce a highly sample-efficient learning algorithm.
    >
    > Then you don't need millions of trajectories per task. You need as many as a human learns from, or fewer. And the data can be messy, just like the data humans learn from. That data could be gathered in a few months.
    >
    > Sceptic: *‘But what about sim to real transfer? Would a learning algorithm discovered using virtual tasks really translate to the real world?’*
    >
    > People get confused here. Trained neural nets generalise badly. A neural net trained on chess generalises badly to Go. But learning algorithms generalise very well. The same learning algorithm that masters chess can also master Go (AlphaZero). The Transformer architecture was developed for processing text, but it also works for sounds, images and controlling agents. The human learning algorithm was "designed" for hunting on the Savanna, but it also works for string theory.
    >
    > So if AI designs a sample-efficient learning algorithm from inside a data centre, it will very likely translate to real-world tasks. (And AI will have access to some real-world tasks so can check and iterate!)”
28. **[^](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#fnrefircxsfwk1kq)**

    Not everyone, though

  
  
[Discuss](https://www.lesswrong.com/posts/8wEAJtLRA3YtaQDxj/why-do-aifp-forecasters-disagree-so-much-on-the-gap-between#comments)
