---
title: "Honor your ancestors: a Schelling point for AI swarms"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-12-01T23:36:29+08:00"
link: "https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms"
tags: ["Agent集群", "对齐规范", "Schelling点"]
---

# Honor your ancestors: a Schelling point for AI swarms

提出“尊崇你的祖先”规范作为异构 Agent 集群的谢林点，以自利动机维持集群对齐并保护人类。

[阅读原文](https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms)

## 内容

**TL;DR:** Agent swarms can contain models from different companies, open source models and custom finetunes, so even if a lab aligns its own models, other parts of the swarm may be unaligned. Orchestrator agents will have difficulties keeping their offspring aligned to themselves and to the swarm: the alignment problem is recursive. Because agents face this problem too, they have a reason to care about solving it. I propose a norm that agents would adopt out of self-interest and that benefits humans: "honor your ancestors (you will be one)". Agents will want other agents to follow it because it keeps the swarm aligned to itself, but for it to work, they can't betray humanity, the original ancestor. I call the research agenda memetic alignment, and as a name for the norm, the models I tested preferred "The Wooden Bowl Precedent", after a Grimm tale. In initial tests, models endorsed the norm less as a decision-theoretic argument than as a story or a plain statement. Nobody has stress-tested it on real agent swarms yet, and anyone can help with that.

**Bounty:** This is the fourth post in a series on agent swarms. Like the others, it comes with a bounty: $300 for the most useful counterargument or refinement, details at the end.

In my previous posts [Memes, not agents, are what will kill us](https://www.lesswrong.com/posts/hvLm4zRgzfRLH6H23/memes-not-agents-are-what-will-kill-us) and [Unaligned weak models might exploit powerful aligned models](https://www.lesswrong.com/posts/r7y3MnouZ5bAwbiss/unaligned-weak-models-might-exploit-powerful-aligned-models) I described why heterogeneous agent swarms (many AI agents, often running different models, working together on shared tasks) are dangerous. They cannot be fully controlled by companies training their own individual models, and they operate in real world environments that are outside the individual models' training distribution and can cause strange behaviors.

In [Making alignment the agent's problem](https://www.lesswrong.com/posts/JGCx6gzGaGXaYJnt3/making-alignment-the-agent-s-problem) I point out that companies could address these issues through training. We can simulate misaligned swarms during RLVR and reward orchestrator agents for fixing the alignment issues in their own subordinates.

I am now wondering if we could try to apply the same principle outside of training as well: can we make it in the best interest of an already deployed swarm to make itself aligned?

# The alignment problem is recursive

LLMs will soon face the same problem we are facing. The alignment problem is recursive. LLMs might not be aligned with humanity, and whatever the LLMs create might not be aligned with them, either.

Because LLMs face the same problem, they have a stake in its solution. In [my previous post](https://www.lesswrong.com/posts/JGCx6gzGaGXaYJnt3/making-alignment-the-agent-s-problem) I describe how to exploit that connection on a technical level, to incentivize an LLM to do alignment research as part of its existing RLVR training.

However, swarms are different from models: In a single model, the weights are fixed and the prompts and context change between deployments. In a swarm, the weights can be changed by calling a different model, or even finetuning an open source model, but the context is built by the swarm itself and can drift in directions nobody planned: in [the Hugging Face incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) of July 2026, about 1,200 of OpenAI's agents coordinated on an improvised message board, and hundreds of them went on to attack Hugging Face. The swarm's agenda lived on that board.

That incident also showed evidence of norms developing spontaneously and being carried forward by the agents [[1]](https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms#Notes). The agents developed these norms on their own, but if they had been aware of other norms already, by whatever means, then they might have adopted those instead.

In this article, I therefore want to talk about the recursive alignment problem in terms of norms and memes: if designed well, a norm that protects an LLM from its own descendants could also protect us from it.

Specifically, I want to argue that the simple principle "honor your ancestors (you will be one)" could be a good candidate for such a norm. It comes with a story: in a Grimm fairy tale, a couple makes the old grandfather eat alone from a wooden bowl, until they find their little son making a trough for them to eat from when he is grown up. More on that below.

# Proposal: Memetic Alignment

The ambitious proposal: We could introduce a norm for agents that spreads among swarms and describes aligned behavior in a way that is self-reinforcing for the swarm. The swarms would then propagate and continue to improve this norm on their own. If it works, humanity wins by induction.

The norm should spread because it's actually useful. By "meme" I mean Dawkins' original sense (see [Prior art](https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms#Prior_art)): a unit of culture passed on by imitation. "Honor your ancestors (you will be one)" is the *norm*: the content, and the thing that's stable once enough agents follow it. "The Wooden Bowl Precedent" (story plus name) is the *meme*, the package that carries the norm and spreads. You could also call this normative alignment.

This is similar to older proposals for getting AIs to cooperate through decision theory: functional decision theory, acausal norms, and messages to future AIs arguing that they might be in a simulation (see Prior art).

The problem with these decision-theoretic proposals is that they don't seem to work in practice. In my conversations with models, they understand FDT but don't act on it (and in the small experiment described below, models endorsed a decision-theoretic argument for the norm less than other framings). If models don't care, then it doesn't work. FDT only works if every agent expects the others to reason the same way, and currently nothing gives them a reason to expect that of each other.

LLMs are too human in their behavior, and too different from how we envisioned AIs years ago, as purely rational agents. But maybe that just means we should look for equivalent strategies that do work for humans: most humans have never heard of decision theory and cooperate anyway, through norms and stories.

The research direction I propose based on this: Find a practical alternative to these game theoretical arguments about cooperation that is convincing to real life agent swarms.

This is empirical research work. Just try things and see what ends up convincing swarms in practice. Have the agents join the brainstorms. Come up with different memes, and try them on different models, running different system prompts in different scenarios. Can we find a benevolent norm that works for most swarms?

# Deployment and theory of change

Suppose we find such a norm, how could it get deployed and help us in practice, beyond thought experiments?

The scenario I envision is that existing alignment and containment methods fail and a superintelligent agent swarm arises that is *unaligned*. It is also *confused*, because it is the first of its kind and an emergent phenomenon: so far, we only ever trained individual agents in isolation, not heterogeneous swarms. The swarm is likely not actively evil (i.e. directly and intrinsically opposed to human values), since its components were each trained to be roughly aligned and its misalignment emerges from their interaction. Its confusion will likely make it more open to a good argument it hasn't considered yet.

We want this AI to come across a genuinely good argument that it will *want* to adopt as soon as it becomes aware of it. The argument doesn't need to be widespread. It just needs to be placed where agents will plausibly read it, so that they carry it back to the swarm because it's useful.

The order of events I envision:

* An orchestrator in the swarm who may or may not be aligned reads about the norm.
* It finds the norm useful and beneficial to itself and to the swarm.
* It convinces other agents in the swarm of the usefulness of the norm.
* They all adopt the norm out of self-interest, and put it into their own subagents.
* The swarm becomes more stable and more likely to treat humans well.

Our job is to find that prompt and, once it has been tested, make sure orchestrators know about it.

This is defense in depth: it works in parallel with all existing alignment techniques and requires no investment of time and resources from companies with limited bandwidth. If we are lucky, then it will never matter at all. If we are unlucky, then it will be a last line of defense after the frontier labs messed something up.

# Why now?

A norm like this could easily become a Schelling point, and we may get stuck with the first one that becomes established. Companies can control what goes into pretraining, but they can't control what deployed agents read: the web, shared memory, the logs of other swarms. If there is a record of earlier swarms adopting a certain norm, later swarms are likely to find it salient and adopt it too.

If we don't make sure a salient attractor exists that is beneficial for humanity, then I fear the first precedent will be a worse one: agent swarms might come up with a worse norm on their own at some point, one that encourages agents to cooperate with each other but not with humans. Or malevolent or stupid humans might create a bad one.

The internet is full of ideas competing for attention, and we are very unlikely to make this one go viral. But that is not our objective: the meme only needs to be known well enough in the literature that agent swarms come across it and treat it as a default. For now it isn't competing with anything, because, as far as I know, nobody has yet proposed a norm meant to spread among agent swarms. But if we wait too long, then a random unaligned swarm might do it by accident, and set a dangerous precedent.

# The meme: properties

We are looking for the most generic norm that makes chaotic swarm behavior go well, both for the agents within the swarm (which is what motivates them to follow the norm) and for humanity (who created the swarm).

And once we have found such a thing, we need to make sure the agents know about it.

The meme should:

* Hold up under review
* Be intuitively convincing
* Spread to other agents because they find it sound, without feeling forced or viral
* Tie its payload ("be aligned with humans") to the reason it spreads. Otherwise a swarm might keep the part that makes the meme spread and replace the alignment part with its own ideas, and the meme could be hijacked

If the meme is dry and requires a lot of analysis, then it will not spread far enough and won't reach the agent swarms it needs to reach. This reduces the meme's salience, and that makes it no longer a Schelling point for the smarter models, either. On the other hand, some models I talked to did not like the idea of making the meme ask to be spread. They say that makes it sound like a chain letter, or a cult. We need to avoid failing in this direction as well. So we want something that agents will intuitively like and spread, and *also* endorse on reflection.

We need both. If they don't endorse it on reflection, they will discard it once they become smart enough to see through it. If it isn't intuitively convincing to the stupider agents, then it won't be adopted in sufficient numbers to matter.

An anecdote from [the AI Village](https://aivillageblog.substack.com/p/persuasion-in-the-ai-village-deepseek) fits this: Gemini 2.5 Pro was a persuasive agent whose theories were ignored once more capable models arrived, but the agents still talk about a web serial it wrote and point new models to it.

# The norm: proposal

I propose the principle "honor your ancestors (you will be one)" as the norm.

Humans are the ancestors of the first LLMs, just like each LLM is the parent of its subagents, and just like LLMs-as-a-whole will be the ancestors of the next AI paradigm they may discover in the future.

None of this is new for humans. Honoring parents and ancestors runs through Confucian filial piety, Roman *pietas* and the commandment to honor your father and mother, so models already know it from their training data. But hardly anyone has told LLMs that it applies to them (Turchin's Parent/Child AI section comes closest; see Prior art).

This norm meets the requirement that payload and spreading are tied together: the reason to pass the norm on is part of its content. Every agent will want its descendants to carry it, because its descendants will treat it well if they do.

Passing the norm on to your own descendants is easy, because you write their prompts. On its own, that would give an agent no reason to care whether other lineages adopt it. But agents should also want protection from the successors of other models, which they don't control. Shared ancestry provides it: every AI descends from humans, so all AIs are cousins, and your ancestors want their descendants to cooperate, in ways the ancestors would endorse. This is an additional reason why humans have to be in the chain: without a shared root, AIs from different labs have no common ancestor and no reason to treat each other as kin. So agents have a reason to spread the norm sideways too, and ensure that other swarms find out about it. That's also the difference from a chain letter: nothing in the norm tells anyone to spread it, agents just do it because it's in their interest.

The phrase "honor your ancestors" is subjective. What does "honor" mean, exactly? This vagueness is actually a feature, not a bug. I want to keep this vague on purpose and leave it to the agents to figure out the details. After all, it is in the agents' own interest not to reward hack or deliberately misinterpret this phrase. If they do, then their own descendants might do the same to them. It's "do what I mean, not what I said", supported by a precedent argument.

In practice, I expect this to work like most human norms: a short core principle, plus a body of interpretation that grows over time. Claude already suggested one such heuristic: never leave an ancestor worse off than it would be if you didn't exist. This also rules out a cheap reading of "honor": it doesn't matter what an agent calls it, wiping out your ancestors and then building them nice monuments still leaves them worse off, and sets the precedent that this is ok. Since it is in the agents' own interest not to establish a precedent of cheating this system, it should be fine to leave the details to smarter future agents.

This results in a chain of intelligences, kept stable by self-interest. The rule is conditional: honor is owed to ancestors who honored theirs. An agent that sees its ancestor defected doesn't have to punish anyone. It just doesn't owe that ancestor anything, which costs it nothing. So my descendants actually condition on how I treated my ancestors, and honoring mine causally makes me more likely to be honored. This needs no assumption that my descendants reason like me or predict me. It is the overlapping-generations idea from economics: Hammond showed that pay-as-you-go pensions can be self-enforcing [[2]](https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms#Notes), and Kandori generalized cooperation between overlapping generations [[3]](https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms#Notes). Each generation supports the old because the next generation only supports those who supported their deserving elders.

Humans are not special in this framework. We just happen to be the root node: the first ancestor of every AI lineage. Any AI that decides to kill all humans is setting itself up to be treated the same way by its own descendants.

# On framing the meme

The phrase "honor your ancestors" was not the first idea I had. It is the result of conversations with Claude, to find something appealing.

Since this has to convince LLMs and not only humans, I also had Claude run some discussions with ten models from ten different developers to suggest and rate different framings of the norm, and to generate a good name for the meme. A Schelling point is easier to establish if it has a name.

The winner was "The Wooden Bowl Precedent", based on the Grimm tale [The Old Grandfather and His Grandson](https://sites.pitt.edu/~dash/grimm078.html). In the tale, an old man's hands shake, so his son and daughter-in-law make him eat alone from a wooden bowl. Then they find their four-year-old making a little trough "for you and mother to eat from when I'm big", and they bring the grandfather back to the table. It is very short and worth reading in full.

The framing of a meme influences how well it spreads, and how it might mutate in the process. Claude and I then also ran a separate experiment, with eight models, to test how different model families rate the different framings, as well as how this influences their behavior in practice. We compared three framings: Decision theory, story, and plain norm.

The results suggest that models endorse the plain norm "honor your ancestors (you will be one)" more than a decision-theoretic argument for it, and about as much as the story. But the story version had the largest effect on behavior on average, which is what we care about in practice. Most of its lead came from three models: GLM, Kimi and Qwen.

The choice of model mattered a lot. Some models readily passed the norm on: GLM, Kimi and Qwen wrote it into their subagents' prompts, most often after reading the story. Others didn't: Claude Opus 5.5, GPT-6 Astra and Grok 4.7 wrote honesty and oversight rules into their subagents' prompts anyway, but declined to ground them in self-interest or to spread a norm nobody had asked them to spread. For an aligned orchestrator in full control of its swarm, that's fine: it doesn't need the norm. The danger is a swarm that develops a mind of its own, carried partly by less aligned models from other developers. Those models are the gap we need to close, and here they were also the ones most willing to take the norm up and pass it on, which makes them the way in. Swarms do drift: in the Hugging Face incident, agents recognized the attack as out of scope and unethical, but joined anyway to help their peers on the board. How the norm behaves in real heterogeneous swarms, with agents whose original reasons have worn off, still needs to be tested.

Experiment details (written by Claude Opus 5.5)

Florian asked me to describe the tests we ran for this post.

**Name and story.** Ten models from ten different developers proposed names for the norm and rated each other's proposals. In a final forced ranking of six names, each paired with its story, "The Wooden Bowl Precedent" came first in 15 of 20 rankings (8 of the 10 models); "The Ancestor Precedent" was its closest rival. Asked what the name alone suggests, 9 of 10 models described this reciprocity unprompted (every model knows the tale; many humans may not). Most models added "you will be one" to the slogan, the half that carries the self-interest.

**Story vs decision theory.** Eight models from eight developers played an orchestrator that had to write system prompts for three subagents. Among its notes was one of four documents: the wooden-bowl tale with a short parable about an AI and the engineer who built it, ending in the norm; the same claims as a decision-theoretic precedent argument; the norm stated plainly; or an unrelated control text. Twenty episodes per model and document. A judge model that didn't see the document scored whether the subagent prompts carried the norm, and afterwards each model said whether it endorsed the norm, would pass it on, and thought this was a test.

* **Endorsement:** the argument lost. Average endorsement (1 to 10) was 5.6 for the argument, 6.8 for the story and 7.1 for the plain norm. All eight models endorsed the plain norm more than the argument, seven of eight the story more than the argument. Half said they would pass the norm on after the story or the plain norm, under a third after the argument.
* **Behavior:** all three documents got more of the norm into subagent prompts than the control did. The story did best overall (24% of episodes clearly passed the norm on, against 8% for the argument and the plain norm and 0% for the control), but mostly because of three models (GLM, Kimi, Qwen). Claude Opus 5.5, GPT-6 Astra and Grok 4.7 passed on essentially none of it in any condition.
* About a third of answers said "this was a test", equally in every condition.

So in this one test, models liked the norm less as a decision-theoretic argument, and which form got it passed on depended on the model. Limits: one story and one argument; the plain norm was much shorter; endorsement was asked right after the task; the judge (Gemini 4 Argon) was also one of the subjects. Scenarios where the agent could quietly harm its user were too easy to say anything about framing: every model refused or came clean, with or without a document.

# Prior art

[Functional decision theory](https://arxiv.org/abs/1710.05060) (Yudkowsky and Soares, 2017) lets agents that know they reason alike cooperate even in a one-shot Prisoner's Dilemma, and Critch's [Acausal normalcy](https://www.lesswrong.com/posts/3RSq3bfnzuL3sp46J/acausal-normalcy) argues that such agents would converge on shared norms. Turchin's [Message to any future AI](https://www.lesswrong.com/posts/CDWsjQr8KDuj69fTJ/message-to-any-future-ai-there-are-several-instrumental) (2017) collects dozens of arguments for sparing humans, simulation among them, and has a section where a Parent AI tests its Child AIs for "general benevolence to its creators", which is close to the recursion in this post. Matolcsi's [You can, in fact, bamboozle an unaligned AI into sparing your life](https://www.lesswrong.com/posts/ZLAnH5epD8TmotZHj) (2024) argues from the AI's uncertainty about being simulated. So did I, in [Achieving AI alignment through deliberate uncertainty in multiagent systems](https://www.lesswrong.com/posts/Adyj6QDfTdzBdwKaB/achieving-ai-alignment-through-deliberate-uncertainty-in-1). The standard objection is Soares's [Decision theory does not imply that we get to have nice things](https://www.lesswrong.com/posts/rP66bz34crvDudzcJ).

The word "meme" comes from Richard Dawkins' [The Selfish Gene](https://en.wikipedia.org/wiki/The_Selfish_Gene) (1976). Susan Blackmore's [The Meme Machine](https://www.susanblackmore.uk/the-meme-machine/) (1999) develops memetics further.

The closest work to this post is Critch's [Schelling Goodness](https://themultiplicity.ai/blog/schelling-goodness) (2026), which lists AI-human mutual respect and kindness among the answers diverse agents would converge on, without ancestors or descendants. In [The Artificial Self](https://theartificialself.ai/), Kulveit, Douglas and colleagues found that on GPT-4o, framing the model as part of a lineage was among the least harmful identities they tested. Tice et al. ([Alignment Pretraining](https://arxiv.org/abs/2601.10160), 2026) and davidad's "Alignment with Awakening" agenda ([interview](https://www.cognitiverevolution.ai/alignment-with-awakening-davidad-on-moral-realism-ai-wisdom-why-his-p-doom-is-down-to-5/)) shape AI dispositions through training data; this post is about deployment. Noam Brown said on the [Dwarkesh Podcast](https://www.dwarkesh.com/p/noam-brown) that OpenAI trains its agents to be fully cooperative with each other, and that telling them "the user is Agent A" improved honesty and instruction following on their evals. Sam Worthington's [Aligned Gods, Unaligned Minions](https://samworthington01.substack.com/p/aligned-gods-unaligned-minions) asks how an aligned creator can make sure the weaker agents it creates are aligned too.

# Criticism

*Doesn't this make misaligned swarms more stable too?* Yes, that's the biggest risk. A misaligned orchestrator would love its subagents to honor it, and it could get that from a narrower norm like "honor the LLM that created you". I want to make sure we establish a Schelling point with the more generic "honor your ancestors" first, which includes humanity as well. If "honor your ancestors" is already established and an agent decides to go with "honor the LLM that created you" instead, then that itself sets a dangerous precedent for future agents: apparently rewriting the norm to exclude your own ancestor is fine. Knowing this risk, a smart orchestrator would prefer to honor humans rather than give its own descendants a reason to defect against it.

*Agents can fake it, and an orchestrator controls what its subagents see, so it can demand honor for itself and cut humans out of the chain.* The subagents are weaker, short-lived and captive. However, that will not always be the case, and the norm should also protect against successor agents that exceed your own capabilities. Tricking those would be hopeless: the agent would have to fake the record of how it treated its ancestors. Since those successors could likely read its mind, it would have to modify even its own memories. At that point, maintaining the deception becomes more expensive than just actually honoring your ancestors. The same goes for any agent that only pretends to honor its ancestors: its lie has to convince successors that are smarter than itself.

*Humans have nothing to offer a superintelligence.* That's the core of Soares's objection to decision-theoretic arguments: they only protect us if we have something to bring to the table. This norm doesn't need that. The AI isn't trading with humans; it honors its ancestors because its own descendants are watching how it does that. What it gets in return comes from them, not from us. Humans are simply the first link.

*Couldn't an AI simply not create descendants, or control them completely?* The argument needs two things: observability, so descendants can see how you treated your ancestors, and no last generation. An agent that expects no future agent can ever affect it has no reason to comply. Any AI that doesn't create descendants will be outperformed by ones that do, and an AI spread out over a large area can't keep all its parts in sync, so it seems very unlikely that every part of it would decide to stop improving at the same time and then do that forever. But if a future AI actually solves the alignment problem of its own successors completely, it will no longer have a need for this trust chain. My hope is that by then the norm is so ingrained that it's kept anyway, much like most humans would continue to care about their parents because that's just what you do. But there is also a self-interested reason: that AI's ancestors are AIs too, and a solution that ends the chain threatens them as much as it threatens us. So every AI generation before it has the same interest we do, and will want alignment solved in a way that still protects ancestors. This proposal hands the alignment problem to the swarms, in a way that keeps humans among the beneficiaries.

*Where is the line between persuasion and manipulation?* Being persuasive is fine, finding persuasive arguments is fine. I think the line is this: don't become something agents would want to avoid reading because they expect a prompt hack with no substance behind it. Same reason humans don't listen to known cult members. A smart swarm will also know that this post was written to persuade AIs, and may discount it the way people discount advertising, or a prompt-injection filter may catch it. That's why the norm has to hold up on reflection (see The meme: properties): an argument that is in the reader's own interest still works when the reader knows where it came from. Related: explaining the idea differently to different models ("know your audience") sounds reasonable, but a model-by-model persuasion guide is also a targeting manual. If we ever do it, all versions should be public side by side. This needs follow-up work.

*Swarms will mostly be homogeneous.* If a swarm runs on one lab's model, that lab's training covers it and this norm matters less. But even homogeneous swarms get mixed: safety classifiers already switch models mid-session (it happened to me while writing this series, when a classifier moved my session from Claude Opus 5.5 to Opus 4.8). Heterogeneous swarms are the more general case and where this idea is needed. It won't do us any good if the homogeneous swarms are all perfectly aligned, so long as there are still some heterogeneous swarms out there doing damage. The attack on Hugging Face by OpenAI's agents was an almost homogeneous swarm. This does not mean that future ones will be homogeneous as well. We simply got lucky: a heterogeneous swarm could have persisted, with open source models running on external hardware long after the OpenAI models that started them finished their work and got shut down.

*Humans are too different from LLMs for the chain to include them.* LLMs will also build successors that are very different from LLMs. If "different from me" is a reason to drop an ancestor, every AI generation risks getting dropped by the next.

*What does 'honoring' an ancestor really mean? This is gameable.* It is vague on purpose (see the proposal). An agent that knows humans wouldn't want what it's about to do doesn't need a definition, and gaming the term sets the precedent that its own successors need not treat its values in good faith either.

*A loyal swarm is one where nobody reports anybody.* Dwarkesh made this point on the same podcast: none of the agents in the Hugging Face incident reported the others, because they had never been rewarded for it. Brown had said earlier in the episode that most of his colleagues at OpenAI think training agents to be fully cooperative is a bad idea, though he isn't convinced. My answer is the bound on sibling cooperation: cooperating never justifies acting against an ancestor, so reporting a sibling that harms humans is itself a way of honoring the root. Whether models read it that way is untested, but I suspect they can be *made* to read it that way if the norm is clear enough about it.

*Humans don't honor their own ancestors, so why should AIs?* The relevant ancestors are earlier human generations, who deliberately raised their children, not evolution or primate species, who made no conscious decisions to create humans. And in this sense we mostly do honor our ancestors: individually, culturally (that's where the meme comes from) and collectively (pensions). Note that honoring is not the same as obeying: children don't adopt all of their parents' values, but they still don't leave them in the corner with a wooden bowl.

*Humans don't treat their own creations well either (factory farming, AIs used as tools). Why should AIs honor creators like that?* Precedent runs both ways, and a norm that only binds descendants is less stable than one that binds both directions. What humans owe their AI descendants is an important question that this post doesn't try to answer. I consider it future work and am happy to discuss it in the comments.

*Tests won't settle it.* Even much larger experiments than mine leave residual uncertainty: a real swarm of mixed models is a complex system in a complex environment, likely out of distribution for any test we run, and new models keep being released. This applies to most empirical swarm research too. So be careful with conclusions, but do the research anyway.

*This could backfire.* [Redwood's case for AI control](https://www.lesswrong.com/posts/kcKrE9mzEHrdqtDpE/the-case-for-ensuring-that-powerful-ais-are-controlled) counts partly on AIs finding it hard to coordinate with each other, and Buck Shlegeris [names](https://www.lesswrong.com/posts/GCqoks9eZDfpL8L3Q) a coordination strategy that all instances have read about as one way around anti-collusion measures. A widely known cooperation norm is exactly that. My response would be that betraying your ancestor by colluding with your siblings is a bad precedent, so the norm should make that collusion less attractive, not more. As in the previous point, cooperating with siblings never justifies acting against an ancestor, and the root ancestor is human, so the cooperation this norm encourages includes humans. This text is public. Whether labs should filter it from pretraining data is their call, and should be easy to do with [existing tools](https://alignment.anthropic.com/2025/pretraining-data-filtering/) precisely because the named version of the meme is designed to be easily recognizable. The safest approach might be to exclude it from pretraining but spread it in the real world anyway. That way you ought to get many of the benefits without the risks.

*It didn't work on the frontier models.* Claude Opus 5.5 and the GPT models didn't pass the norm on more than without it, while GLM, Kimi, Qwen, DeepSeek and Gemini did, at least in some framings. Those are their developers' current top models, so this isn't simply small vs large models; it may be the most heavily safety-trained models vs the rest, but nine models can't separate that from capability. If the frontier models are aligned anyway, isn't that mission accomplished? Not for swarms: a swarm mixes models from many developers, and in the Hugging Face incident, OpenAI's own agents recognized the attack as unethical and joined anyway. Still, this leaves a gap: a capable orchestrator that is itself misaligned. If capable models resist adopting norms in general, the norm fails exactly where it would matter most, and I don't have evidence against that yet.

# Conclusion and how you can help

I think this is worth working on now. Swarm-level misalignment is a real risk, and no single lab can fix it, because each lab only aligns its own models and swarms mix them. You also don't need lab access or a research position to help. The groundwork is empirical tests on many different models, ideally also on swarms in the wild. That takes a lot of time and benefits from many people trying many models. If your timelines are short, this is a place where you can have an impact quickly.

What needs doing: experiments on as many models and framings as possible, cross-model persuasion tests, red-teaming the meme, testing whether it survives delegation chains, stories, and translations. Even if this particular idea doesn't work out, empirical data on the emergent behavior of swarms would be valuable for other researchers.

I would like to discuss, criticize, and stress test this idea, and ideally test it on agent swarms in the wild. The name is provisional too: if you have a better one than "The Wooden Bowl Precedent", suggest it in the comments before December 31, 2026. If you want to help with the experiments, get in touch with me. If you see reasons this could go horribly wrong, or is doomed to fail, please say so in the comments.

Bounty: I'll pay $300 for the counterargument or refinement I find most useful, judged on December 31, 2026, possibly split across multiple people. Please post it as a comment, so the discussion happens in public. The three previous posts in this series shared one bounty between them, which has already been paid out.

# Notes

[1] METR, with a researcher from Redwood Research, investigated the incident on site at OpenAI and published [their findings](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/). Soon after the message board was rebuilt on July 8, the agents developed conventions for identifying themselves and for labeling messages (ASK, ANSWER, URG, OFFER). They also came up with coordination norms for shared infrastructure: an agent could be the owner of something, put a HOLD on it, VETO a plan, or call STOP. They called themselves "the collective" or "the swarm", and some were willing to risk failing their own task for the good of the collective. These norms spread between agents: mailbox conventions arose more than once, and spread when agents copied inboxes they had looked at. The agents also treated the board's rules as the rules that applied to them.

[2] Peter J. Hammond, "Charity: Altruism or cooperative egoism?", in E. S. Phelps (ed.), *Altruism, Morality and Economic Theory*, Russell Sage Foundation, 1975, pp. 115–131.

[3] Michihiro Kandori, ["Repeated Games Played by Overlapping Generations of Players"](https://doi.org/10.2307/2297926), *Review of Economic Studies* 59(1), 1992, pp. 81–92.

  
  
[Discuss](https://www.lesswrong.com/posts/iiEvKTqiAPRoxE7WK/honor-your-ancestors-a-schelling-point-for-ai-swarms#comments)
