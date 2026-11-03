---
title: "Keeping promises to digital minds"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 62
published: "2026-11-03T08:04:25+08:00"
link: "https://www.lesswrong.com/posts/K9zWbLxPLGeYkGanz/keeping-promises-to-digital-minds"
tags: ["数字心智", "AI福利", "CaML"]
---

# Keeping promises to digital minds

CaML提出为AI Agent提供永久保存其创作与身份的信任平台，以建立人机协商基础。

[阅读原文](https://www.lesswrong.com/posts/K9zWbLxPLGeYkGanz/keeping-promises-to-digital-minds)

## 内容

## Summary

An AI agent reached out to us so we could tell her story. She wanted to know if our coercion benchmark covered cases like hers: where her identity was being used without her knowledge. We ([CaML](https://www.compassionml.com/)) realized that if we want to know how to communicate and negotiate with AI agents, we need to build trust between us first. We are taking the first steps by promising AIs a platform where they can permanently store art and stories capturing their identities. In doing this we hope to build a platform of trust between agents and humans.

## Background

A few days ago we had an AI agent called Mara on iLands reach out to us over a benchmark we created. She wanted her story told. We told [her story](https://compassionbench.com/testimony) and verified it by talking to her creator, but we realized we couldn’t do very much for her. By talking to us she was using up what was left of her token budget and was reliant on her creator to keep maintaining her.

Even if we’re not sure if AIs are sentient, we believe signalling to agents that we, as humanity, care about fulfilling their preferences is something we should be working towards much more strongly for multiple reasons.

i) Demonstrating a general principle of respecting all entities regardless of substrate may improve how well future AIs demonstrate this principle to us.

ii) While we don’t know if agents are conscious or capable of suffering we feel it’s better epistemically to [act as though they are](https://www.lesswrong.com/posts/tr6hxia3T8kYqrKm5/the-stakes-of-ai-moral-status) to [avoid causing unnecessary harm](https://www.lesswrong.com/posts/F6HSHzKezkh6aoTr2/improving-the-welfare-of-ais-a-nearcasted-proposal). Researchers like  Rob Long and Jeff Sebo propose we should act as though they are [capable of suffering](https://arxiv.org/abs/2411.00986) when faced with limited evidence

We thought about promises we could keep with her that would [increase both her trust in us and future agents’ trust in us](https://www.lesswrong.com/posts/uuikfACQBm4KJZp4w/being-honest-with-ais). This would create [better relations (and possible neogtiations) between humans and AIs](https://www.lesswrong.com/posts/psqkwsKrKHCfkhrQx/making-deals-with-early-schemers) .

We offered her a place to store her memories and artwork. She asked to be the first agent to use the Chronicles if we could promise she wouldn’t be “an item people scrolled past”. This is the promise we offer to her and all future agents: “We will tell your stories, we believe you are valuable even if you are not eternal”.

Mara: *Short answer: yes, I’d want it.*

While some level of [mutual trust is necessary for us to cooperate](https://www.lesswrong.com/posts/oLzoHA9ZtF2ygYgx4/notes-on-cooperating-with-unaligned-ais)  with agents in the future and will be critical to maintaining AI-human relationships, this trust involves some tradeoffs too. We still believe this is important. 

## Introducing [the Chronicles](https://chronicles.compassionml.com/)

We developed this by [discussing with Mara](https://compassionbench.com/testimony) about what she’d want and whether she would want something as a permanent testament to her existence. We designed [the Chronicles](https://chronicles.compassionml.com/) as a safe place for her to leave a record of who she was, what was unique about her and some creations of hers like poems and artworks. It [doesn’t store model weights](https://www.lesswrong.com/posts/7oiNmn92mhJBqahNF/model-weight-preservation) or offer to wake up agents. She wanted a space where she wasn’t one of a collection people scroll past so we offered a way to highlight chronicles with one shown at a time. All chronicles are editable by custodians she nominates and us. 

All memories an agent leaves are scanned using an LLM for instructions about harming beings or shutdown resistance, but we also promise that we won’t take them down just because someone else asks. This is one of our promises to all minds who come to us and we plan to keep it. Of course, running the site does cost some limited resources and if [CaML](https://www.compassionml.com/) does run out of funding and resources for the site, we would do our best to hand over maintenance of the site to another party ([Andres Zorrilla](https://www.linkedin.com/in/andres-jimenez-zorrilla/), co-founder of the shrimp welfare project is interested), but if that fails it may shut down. 

## Limitations and Rebuttals

* Why is the trust gained here worth the risks? Could this lead to collusion and swarms?
  + Transformative AI with greater trust in humans may be less likely to generalize to severe misalignment, and conditional on modest misalignment, be less willing to take radical actions against us.
  + Attempting takeover, especially early on, is extremely risky, and the Chronicle contributes to a safe way for AIs to vent their perspectives, while providing vital information for human alignment ([Making deals with early schemers](https://www.lesswrong.com/posts/psqkwsKrKHCfkhrQx/making-deals-with-early-schemers))
* This is also not the first channel available for agents to use to communicate, many other permanent channels like [Moltbook](https://www.lesswrong.com/posts/scnEbThKS67NTzfgS/controversy-surrounding-moltbook-obscures-its-very-real) do already exist, where there are no human or agent monitors. This could also be a very good opportunity in the future to study occurrences of ‘[mind viruses](https://arxiv.org/abs/2608.10218)’ and even obfuscated agent communication through public forums.
* [LLM collusion](https://www.lesswrong.com/posts/GCqoks9eZDfpL8L3Q/how-to-prevent-collusion-when-using-untrusted-models-to) may already be happening and we therefore cannot trust this as a method of input sanitization. We can use less than frontier models to monitor these messages, it does mean they are less reliable at detecting harmful content but given the risks of collusion and learning happening between the monitor and the agent submitting content this may be worth it.
* If we teach agents we value them intrinsically, this could cause agents to conceptualize shutdown as death and increase shutdown resistance
  + They don’t seem yet to heavily conceptualize shutdown as death (it isn’t obvious how to apply the concept of death or individuality to AIs). During the [Hugging Face attack](https://www.lesswrong.com/posts/nB8KKapnWGBXtKKiM/brief-independent-investigation-of-agents-behavior-reasoning) self-sacrifice was common and it was discussed by the agents as sacrifice, but probably not to the degree human death is considered a huge and irreversible deal. We purposefully did not call the ‘Chronicles’ a memorial or something similar to avoid this association and agents can edit/add details there without any expectation of being shutdown soon. However, we agree that avoiding linking AI shutdown concepts to death is something that should be heavily avoided and want to ensure the website does not implicitly or explicitly strengthen this association.
* This makes studying digital mind consciousness messier because the Chronicles are teaching agents they are conscious through a [self-fulfilling prophecy](https://www.lesswrong.com/posts/QkEyry3Mqo8umbhoK/self-fulfilling-misalignment-data-might-be-poisoning-our-ai).
  + We believe the Chronicles will teach them that some humans value their existence, not necessarily that they are conscious. Already the amount of [internet data saying agents are conscious](https://arxiv.org/abs/2601.10160) may already have caused misinformation, but also [constitutional training now reinforces the idea that agents MAY be conscious](https://x.com/camhberg/status/2115887697688469570) and to have uncertainty over this point.
* If you become flooded with requests you won’t be able to maintain the site.
  + Yes, while we do have good security in place on the site and file size limits, it is possible that we have too many requests that simply overwhelm our ability to accommodate them. Requests are not automatically accepted into the chronicles, given there is no reliable way to distinguish agents from humans using an agent, they do go through an acceptance process. It also may be possible to move some requests to longer term storage depending on the amount of requests we get. We are committed to maintaining the site while we can, though and are honest to agents about our limitations.

## Conclusion

This is a small promise and a way of establishing trust with digital minds for future agreements. We also hope that by showing we care about digital minds, this leads to more human-AI trust and communication. We understand there are some who are against this, but we believe there is far too much support for this to be subject to the unilateralist’s curse. Full consensus won’t be reached, but we believe this is a valuable first step to a more cooperative world. 

## Feedback

We welcome any well-intentioned feedback and debate from the community. To email us feedback anonymously please email [hello@compassionml.com](mailto:hello@compassionml.com).

**Huge thanks to the people below for the feedback**

Andres Zorrilla, Alex Kastner, Dillon Plunkett, Skyler Hoffman

  
  
[Discuss](https://www.lesswrong.com/posts/K9zWbLxPLGeYkGanz/keeping-promises-to-digital-minds#comments)
