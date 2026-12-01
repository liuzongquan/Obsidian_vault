---
title: "Why we shouldn’t go all-in for inference-only verification to pace frontier AI development"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 76
published: "2026-12-01T10:47:24+08:00"
link: "https://www.lesswrong.com/posts/nj92z7dKLakFmwzXx/why-we-shouldn-t-go-all-in-for-inference-only-verification"
tags: ["推理验证", "算力核查", "训练验证"]
---

# Why we shouldn’t go all-in for inference-only verification to pace frontier AI development

LessWrong文章主张不应把技术与政策押注集中在仅推理验证，需同步推进训练验证。

[阅读原文](https://www.lesswrong.com/posts/nj92z7dKLakFmwzXx/why-we-shouldn-t-go-all-in-for-inference-only-verification)

## 内容

First thing first -

What this post is about:

* a caution against putting all/most technical and political bets into inference-only verification

What this post is NOT about:

* An argument that inference-only verification is useless, or that we should stop working on it
* An argument for going head on into training verification

1. *Inference-only verification* refers to mechanisms intended to establish that monitored compute is only used for inference from permitted models. Technical checks could include sampled recomputation or zero-knowledge proofs, alongside measures to account for undeclared computation. Such mechanisms could help support a verifiable, coordinated global pause on training. Another approach would be *training verification*: checking that training complies with agreed restrictions, such as certain training does not go beyond x amount of FLOPs. This is arguably more technically demanding, but would allow some training to continue.
2. There seems to be growing interests within the compute verification community in prioritizing inference verification. For instance, [AI 2040](https://ai-2040.com/supplements/verification-plan#why-do-we-recommend-this) explicitly proposes focusing inference-only first, followed by verified training. More recent **technical** developments on inference-only verification include those at [Amodo](https://amododesign.com/notes/2026-06-29-inference-verification-prototype/) and [SASH](https://www.aisafety.sg/research/what-proving-llm-inference-actually-costs-research-note), and even more recently at Anthropic with its [Flashprove](https://www.anthropic.com/research/provable-inference).
3. While these efforts are exceedingly important and truly applaudable, I’d respectfully caution us against putting all/most our bets in inference-only verification, while making training verification our “tomorrow’s problem” (or in the words of AI 2040, a “2030” problem), for the following reasons:
4. First and foremost, inference-only approach is not bullet-proof technically speaking, in its current form at least. Most notably, **a huge share of reinforcement learning computation consists of inference**. As such, with the presence of even just a very small amount (AI 2030 forecasts it to be at 1%) of unaccounted compute (or some may refer as “dark compute”), training could technically still take place. [This analysis](https://www.lesswrong.com/posts/Xzf3eMnhTko7AxnEy/can-governments-quickly-and-cheaply-slow-ai-training) explores that possibility, assuming dark compute level at ~5%.
5. Further and perhaps more importantly, **a prolonged inference-only regime could also exacerbate the problem of extreme power concentration** and help fulfil the “regulatory capture” prophecy. If existing models remain commercially usable while competitors cannot train alternatives, the owners of the strongest permitted models essentially gain protection from competition. If those owners, who are already already making lots of financial fortunes by training and selling existing frontier models, also influence which models or exceptions get approved, such “first-mover advantage” would likely to compound even more. It’s also note-worthy that “regulatory capture” does not only take place between companies, it also does between states - if such concentration of power materializes at a state-level because “middle-powers” are not allowed to do any kind of training at all (as required in an inference-only verification regime), such regime also risks pushing us further towards an even more bipolar world order (and thus arguably more destabilized). This might be acceptable in the short-run if the agreement is merely targetting China and the US (they may indeed have no problem whatsoever with a bipolar world order; yet it remains unclear to me how such agreement can be robust without international buy-in given “compute smuggling” knows no geographical boundary, see [this](https://www.nytimes.com/2025/10/09/technology/nvidia-chips-china-megaspeed.html) for instance), yet if the ultimate goal is to get international buy-in to make this a truly international coordination, this may come back to bite us at some point!
6. **We are not advocating for a blanket pause on all kinds of AI development, the goal is to pace development towards AGI in order to buy time.** That distinction matters. We may want to permit lower-risk, specialized, legitimate training (such as for medical research) and safety research while restricting work that substantially advances frontier capabilities. In a way, inference-only verification is a much more extreme policy regime in the sense that it forbids **any** kinds of AI training, while a long-term policy for such complicated matter may call for a more nuanced approach. Developing ways to verify permitted training would give us more political options on the table for pursuing the actual objective. The timeline here is also immensely important - the time that we buy from inference-only approach should be long enough so that we figure out what to do about AGI and/ or have a more comprehensive mechanism to verify training as well, but not too long to the extent the problems I laid out above become irreversible. Perhaps more fundamentally, we should also be clear about WHY we are pausing training in the first place. According to AI2040, it seems like the pausing is at least partly for us to figure out how to do training verification properly. If that’s the case, then I’m struggling to reconcile how are we actually going to conduct R&D on training verification if no training is allowed at all during that period of time?
7. Relatedly, **stopping all training may not even be a realistic or durable political goal** (some may even find it morally dubious given points 5-6 above)**.** A blanket restriction asks researchers, smaller firms, and countries pursuing lower-risk applications to accept costs alongside frontier developers. That could make an agreement harder to negotiate and sustain, even if the rule is simpler to verify. Our bottom line should always be - more technical options open up more political options.
8. To conclude, with both technical and political robustness in mind, I’d like to call on the following:
   1. much better threat modelling and red-teaming on inference-only verification, especially in light of the combination of RL and dark compute, and subsequent efforts into mitigations
   2. more intellectual honesty with regards to the policy/ political implications about inference-only verification (or indeed, any kinds of verification regime)
   3. broaden the scope of R&D regarding verification mechanisms NOW so we avoid putting all eggs in one basket

This post grew out of numerous (and often very lengthy) discussions with residents, research managers and mentors at the [Frontier AI Security Residency (FASR)](https://www.securefrontier.ai/), for which I’m very grateful. I’d like to thank Dale SL and Pierre Peigné for their feedback on an earlier draft. All errors remain my own.

  
  
[Discuss](https://www.lesswrong.com/posts/nj92z7dKLakFmwzXx/why-we-shouldn-t-go-all-in-for-inference-only-verification#comments)
