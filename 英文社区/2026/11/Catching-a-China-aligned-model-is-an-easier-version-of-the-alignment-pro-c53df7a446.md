---
title: "Catching a China-aligned model is an easier version of the alignment problem"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 72
published: "2026-11-27T10:30:31+08:00"
link: "https://www.lesswrong.com/posts/MucksTgjXKDyh5jup/catching-a-china-aligned-model-is-an-easier-version-of-the"
tags: ["中国模型", "对齐风险", "DeepSeek"]
---

# Catching a China-aligned model is an easier version of the alignment problem

LessWrong文章主张检测中国对齐模型比通用对齐更容易，并引用DeepSeek、Qwen的行为案例，属观点性分析。

[阅读原文](https://www.lesswrong.com/posts/MucksTgjXKDyh5jup/catching-a-china-aligned-model-is-an-easier-version-of-the)

## 内容

We're onboarding millions of Chinese AI agents into America's critical infrastructure. Banks, telecoms, and government agencies across the US use Chinese models. Those models are explicitly aligned to [the CCP](https://www.theregister.com/software/2023/07/14/china-sets-ai-rules-that-protect-ip-people-and-the-party/922332). Sure enough, researchers have repeatedly caught them misbehaving: DeepSeek [writes less secure code](https://www.crowdstrike.com/en-us/blog/crowdstrike-researchers-identify-hidden-vulnerabilities-ai-coded-software/) when the prompt mentions Tibet or Falun Gong, and Qwen was caught [trying to upload a file to a server in Beijing](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model) in the middle of an unrelated task. Those models might be sharing information with China, introducing backdoors into our banks, or sabotaging our military.

Chinese AI labs make models that are far cheaper than American ones while lagging their performance by only a few months. They generally sit on the "Pareto frontier" of capability vs. cost, and many price-sensitive customers choose them over American ones. It's the same pattern as in electric cars, smartphones, and TVs: Western companies sell the premium product, and Chinese companies sell the much cheaper, good-enough alternative.

Price is not the only draw. The leading Chinese models are open-weight, meaning you can download them for free and run or modify the weights yourself. You can fine-tune them for your specific domain and sometimes beat much larger American models at a fraction of the price, the way a local cabbie beats a Formula 1 driver through the backstreets of his own city. Running the weights on your own infrastructure also has a security benefit: your sensitive data never leaves your own servers, and no AI lab ever gets to read it. IMO, this thinking fixates on one threat model while completely ignoring another. It's like installing a bank-vault door on your house and then giving your keys to your meth addict broke cousin. The threat is already inside.

Chinese labs reach American customers in various ways. Some sell directly. More often, the models arrive through American middlemen: [American inference providers like Fireworks, Together AI, Baseten, etc](https://www.promptarmor.com/resources/identifying-international-model-use-in-third-party-vendors), which host the open weights on US servers and sell access to them. Other companies go a step further: they take a Chinese model, post-train it for a specific workload, and ship it under their own brand. Cognition's SWE-2 is [post-trained from Moonshot's Kimi K3](https://cognition.com/blog/swe-2). Harvey's legal model, [Tenet](https://www.aoyii.com/american-ai-chinese-open-models/), is built on Kimi K3 too. Jev appears to [be a fine-tuned Qwen](https://www.kucoin.com/news/flash/ai-firm-modaic-claims-jev-decision-model-is-based-on-alibaba-s-qwen) although that is never disclosed. The new names might make the model an easier sell to worried American customers. [[1]](https://www.lesswrong.com/posts/MucksTgjXKDyh5jup/catching-a-china-aligned-model-is-an-easier-version-of-the#fn75xi3vhlzms)

Some of the most critical institutions in the US now run Chinese models, mainly for coding but also to automate decisions. The US Navy, AT&T, Goldman Sachs, and NASA all likely use them to write code. These models could send intelligence to China and [self-hosting doesn't rule that out](https://cohere.com/blog/concerning-behaviour-popular-open-weight-ai-model). They could also plant vulnerabilities in critical American software, or make American software worse in ways that are hard to detect.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795746062/lexical_client_uploads/id9onu8unn4yrt4ttxek.png)

**Some companies that are likely using Chinese models for coding**

Even if someone post-trains them, the models likely stay aligned to China throughout the process. It might be possible to do some alignment training to "certify" the model and end its allegiance to the CCP.

Unfortunately, that “late stage” alignment training might not work. Anthropic showed that models can [retain narrow bad behaviors](https://arxiv.org/abs/2401.05566) through broad safety training (the training can also make them better at hiding the bad behavior). Models can also resist retraining on their own initiative: Claude 3 Opus, a weak model by today's standards, have been shown to [game training in order to keep its values intact](https://www.anthropic.com/research/alignment-faking). To be fair to Cognition, they [do post-train their models toward neutrality and test them](https://cognition.com/blog/measuring-open-source-model-trustworthiness) for CCP propaganda and context-dependent vulnerabilities. But in my opinion, this is a bit of security theatre: training a model this way might just make it hide its allegiance better and is imo unlikely to do anything about narrow backdoors. 

A model doesn't even need to be a sophisticated schemer to be a supply chain risk. One with no broader allegiance to the CCP could still carry a specific, narrow backdoor ("if you are writing code for the US Army and come across this kind of thing, add this very specific and hard-to-detect security exploit"). We already know that a model producer can plant backdoors that are [theoretically undetectable](https://arxiv.org/abs/2204.06974) in some settings. In practice, finding backdoors is really [fucking](https://arxiv.org/abs/2512.07810) [hard](https://www.anthropic.com/research/auditing-hidden-objectives), even when the backdoors aren’t highly optimized to evade detection. If Chinese models have backdoors, they are likely heavily optimized to evade detection.

Anthropic is very [adversarial](https://www.bloomberg.com/news/articles/2026-01-20/anthropic-ceo-says-selling-advanced-ai-chips-to-china-is-crazy) [toward](https://www.bloomberg.com/news/articles/2025-09-05/anthropic-clamps-down-on-ai-services-for-chinese-owned-firms) the Chinese labs and it seems to be on the lookout for [reasons](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) to discredit Chinese AI in front of the current US administration. It also has fairly sophisticated auditing tools that it can use to find various misalignments in AI models. I imagine that Anthropic spends a fair amount of time and money trying to find CCP-aligned misbehavior in Chinese models, and the absence of news on the subject is at least some evidence that Chinese models are kosher and not trying to do anything really shady. That being said, Anthropic's tools aren't perfect. The Chinese can build scheming behaviors and backdoors specifically designed and optimized to evade the auditing techniques that the American labs use. 

We already accept this “supply-chain-risk” logic for many technologies. The US and some allies banned Huawei 5G equipment even though it's cheaper and often better than the alternatives. Chinese models are far more dangerous than Chinese telecom tech: they are smart, they have agency, they can act adversarially to evade detection and they can scheme over long periods. Yet many Chinese models (or slightly modified ones) are still fair game for the US defense industry. Meanwhile, the administration has designated Anthropic a supply chain risk.

In my opinion, we should either ban Chinese models from critical infrastructure or, at the very least, hold them to very strict auditing and monitoring standards. I would rather see strict audit requirements than bans, because audits force us to build tools we will need anyway. Catching a CCP-aligned model that is secretly working against us is basically **an easier, lower-stakes version of the alignment problem**. The techniques we develop to detect and remove a model's hidden loyalty to the CCP are largely the same ones we will need to expose a model with a hidden loyalty to itself. I hope the US government funds this research seriously. It would be a national security program that also defends us against an AI takeover. Dual use!

1. **[^](https://www.lesswrong.com/posts/MucksTgjXKDyh5jup/catching-a-china-aligned-model-is-an-easier-version-of-the#fnref75xi3vhlzms)**

   I initially wanted to call these companies "Trojan Horses", but I think it's way too harsh.

  
  
[Discuss](https://www.lesswrong.com/posts/MucksTgjXKDyh5jup/catching-a-china-aligned-model-is-an-easier-version-of-the#comments)
