---
title: "Did AI synthesize novel viruses? …Not really"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 78
published: "2026-12-04T02:31:34+08:00"
link: "https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really"
tags: ["基因组语言模型", "噬菌体", "论文复评"]
---

# Did AI synthesize novel viruses? …Not really

LessWrong作者复评Science论文，指出基因组语言模型合成的噬菌体与原病毒组成高度相似，并非真正全新病毒。

[阅读原文](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really)

## 内容

Not yet, anyway - but still, let's stop while we're ahead.

> In the poem analogy, it’s like: you have a giant LLM trained on the whole internet - but then you fine-tune the LLM on 15,000 poems, including 134 copies of Rime of the Ancient Mariner. And you ask it: “hey, tell me a long-ass poem about a guy who kills an albatross, that starts out with: *“It is an ancient Mariner, and he stoppeth one of three”*. And the LLM is like, okay, listen to this one: there was this guy, but instead of the cross, the albatross around his neck was hung.  
>   
> And then you go on about how you’ve made an LLM that writes poetry. No, man, you made an LLM that knows Rime of the Ancient Mariner!

Bacteriophages are one of the few things I have some actual academic cred in. There’s a reason they’ve been the [mascot](https://eukaryotewritesblog.com/) of my online writing for a decade. As such, in September 2025, I was intrigued when someone showed me the preprint paper [Generative design of novel bacteriophages with genome language models](https://www.biorxiv.org/content/10.1101/2025.09.12.675911v1), in which researchers Samuel King et al claimed to use a genomic large language model - like a regular large language AI model, but based on genetic sequences instead of language - to generate viable novel bacteriophages. And I was like:

It’s cool that you can do this! Please stop.

…Then I forgot about it for a year, and then the preprint blossomed into a [Science article](https://www.science.org/doi/10.1126/science.aec2657) in late summer 2026. I saw some articles being like “this has good implications for medicine!” and I was like, *man, I don’t think it does.* "I should write about this," I thought.

Then some other stuff happened and I forgot again, but I’ve finally actually read the damn paper, plus done other research, and here’s my takeaways:

1. They didn’t really make totally novel viruses. The phages they successfully synthesized were >98% compositionally identical to existing phages.
2. Synthetic phages do not improve the state or viability of phage medicine.
3. This experiment was, from a biosecurity perspective, *fine I guess*, but the whole genre of research is so obviously risky that everyone should stop doing it.

So it’s less crazy than the news articles made it sound. Like, it's not good, but it's not a huge deal yet.

And then, while I was writing this, [a company synthesized a phage using this method and *claimed they gave it to a human* *as medicine*](https://www.radicalnumerics.ai/blog/omnii-phage). The risk from doing this *also* seems extremely low, but again, it doesn’t seem like the fact that it was synthetic was providing any benefit, and also it doesn’t look like they ever tested this in animals. So that was a weird thing to do!

Today’s post will only explore Point 1: “King et al didn’t really make totally novel viruses. The phages they successfully synthesized were >98% compositionally identical to existing phages.” Future posts will cover the remaining points but this one took me long enough as is.

# **So did AI make a totally new phage?**

Their successful phages, the ones they actually managed to turn from AI dreams into real viruses, ended up having 93-99% sequence similarity with existing phages, and were 98%+ made of the exact same proteins. I’ll elaborate on how we got here, but first of all, if you’d seen headlines like [“Researchers use AI to design functional bacteriophage genomes from scratch”](https://www.news-medical.net/news/20260807/Researchers-use-AI-to-design-functional-bacteriophage-genomes-from-scratch.aspx), this might surprise you.

Like, okay: a decade ago, if you saw the headline “AI writes poetry from scratch”, you would expect you were going to read a new poem that did not previously exist. And that’s *definitely* what you’d expect now, when AIs write poetry from scratch all the time.

But if you went and read that poem from the headline, and saw that it was 98% the same words in the same order as Samuel Taylor Coleridge’s “Rime of the Ancient Mariner”, you would be a lot less impressed!

And okay, *maybe* you’d look into it more and notice there’s some weird subtle process involved, so that the AI was kind of recreated the text itself rather than directly copying the original. And okay, maybe the 2% of words it changed were interesting in some way. But at the end of the day, it didn’t make a new poem. It still *indirectly* copied the original. *That* is the situation I believe we’re dealing with here.

Allow me to explain.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/nqqyq63gofww0dzvdlf1)

---

The process that King et al used to create these viruses was kind of weird and not what I expected, so let me try to break it down as I understand it. Please note that while I am a phage guy, I am not really a machine learning guy, so I’m kind of playing outside baseball interpreting this.

Some of the authors on this paper were also the researchers behind the genetic language model Evo. Evo 1 and 2 were used in this experiment; think of these as, say, an older and a newer release of Claude or ChatGPT. These genetic models work the same way as large language models, except that instead of written text, they’re trained on vast stockpiles of genome data and annotations (e.g., brief notes on the genes and functions of genes contained within those genomes.)

For this test, the goal was to get the models to use their knowledge to make up phage genomes, based on famous model organism ΦX174.

ΦX174 is a little bacteriophage, a virus that infects the even more famous model organism *Escherichia coli*. Its genome is a tiny 5386 base pairs long (roughly as many words as there are in “Rime of the Ancient Mariner”, as it happens). These base pairs code for 11 different proteins, though many of these proteins overlap each other in the genome - the end of Gene A might be the start of Gene B and so on - so each gene is a bit longer than you might expect. This kinda bullshit is common in viruses with compact, efficient genomes.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/ksiq3rcdee6m73ryeigh)

ΦX174 genome map by [Emannuel Douzery](https://commons.wikimedia.org/wiki/User:Manudouz), under a [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) license. Each colored box is a different gene, meaning that it is the code for a particular protein.

And these specs are pretty typical for small viruses, but let’s take a moment to think about what they mean. Each of 3 DNA base pairs code for one amino acid, so it’s the information for at most 1795 little protein building blocks, and they have to make up enough proteins to do 11 jobs. Also, it only contains the instructions for *11 different proteins.* Our human cells have, scientifically speaking, *gazillions* of different membrane proteins, enzymes, replicating tools, repair tools, signalling molecules... Our cells are cruise ships and aircraft carriers. ΦX174 is a bicycle made of just 11 different pieces.

Our cells are full library shelves; ΦX174 is a poem.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/conortdohxpszttejek2)

In fact, here it is: the whole genome of ΦX174. We're talking about things that are this long.

And all of this is good context when you think about those sequence similarity numbers. Like, we talk about humans and chimps or whatever being 99% genetically similar (and this is actually a totally different way of measuring genetic relatedness, this is actually a whole art form that even I don’t really understand, but it’s simpler for smaller genomes anyway so let's just ignore that for now) - but for the 3,055,000,000-base-pair-long human genome, a 1% difference still represents millions and millions of one-by-one base pair mutations between them!

(Mutations can happen in different ways, but let’s just take the most common, which is that a single base pair - that is, a single genetic A or C or T or G - gets mis-copied or added or deleted as the DNA and cells reproduce.)

That's why a human and a chimpanzee look so different and act so different; they have different stuff going on genetically - a lot of innovations and and tweaks and changed genes.

Meanwhile, a 1% difference in between two versions of ΦX174 is, like, 50 tweaked base pairs. That’s really not very many!

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/jdbtsf3kzoascd8owssd)

From Page 5. A "non-synonymous mutation" means that the mutation actually affects what protein is produced. More on this to come.

Okay. That’s your background context.

# How did the AI models make phage genomes?

Like I said, the original AI models Evo 1 and Evo 2 were trained in the first place on a bunch of different genomes from all across the tree of life. This is similar to how major AI models (ChatGPT, Gemini, Claude) were trained on lots and lots of data from books and the internet.

But then, for this experiment, these models were further refined (“fine-tuned”) by further feeding. Part of them was feeding this 15,000 *Microviridae* genomes from various other databases.

*Microviridae* is [the viral family](https://ictv.global/report_9th/ssDNA/Microviridae) that ΦX174 belongs to.[[1]](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#fn0tt7wn3997or) Viral families are not especially close-knit; in fact, the most disparate members of this genome may *have no real sequences in common*.[[2]](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#fn9ewnnuc5o1) Naively, we might assume this dataset contained *some* ΦX174 relatives, but not that many.

In fact, we know that it contained 134 very close relatives.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/cjah8ovjr26x3dwogjtt)

The "raw *Microviridae* data" was the fine-tuning data. From "Supplementary Materials for Generative design of bacteriophages with genome language models" (I think the BioRxiv version), page 3.

Oh, and what about the rest of those fine sequences? ...I thought that some members of *Microviridae* had no sequence identity in common with each other, anyhow, because of a chart I found about *Microviridae* classification... but I can't show you because I closed the tab and now I can't be bothered to find it again. But this other chart in King et al showed the % sequence identity between genomes in the pretraining corpus vs ΦX174 **(red box)*****,*** and it looks like there was an appreciable amount of genetic similarity? But whatever. Mostly, different members of *Microviridae* aren't *that* similar. But notice that little spike at the end **(orange arrow)**, which likely represents the 134 "ΦX174 variant sequences".

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/eyqvjbxdyvup936b5izx)

Note that they're *really* close to ΦX174, like, >98% sequence similarity. See how many of them are stacked up at the 100% mark **(red arrow)**? All those ones are literally identical to ΦX174.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/uaesskauradb1qpvlvb9)

"ΦX174 variants" are the tagged ones from the pretraining corpus. I'm PRETTY sure the x-axis is measuring % similarity to ΦX174.

So at this point, it's akin to, like... training an LLM on lots of different pieces of text (e.g. many different genomes). And then you fine-tune it on a collection of 15,000 pieces of poetry (the *Microviridae* genomes). This collection is something in between "literally an unbiased random selection of all poems" and "pretty wide-ranging but with a bias towards pre-Industrial ballads." Okay, fine. But you know for *certain* that this collection includes 134 copies of Rime of the Ancient Mariner (ΦX174 genomes).

Oh, and remember the internet? You also have however many *Rime*s *of the Ancient Mariner* are on that.

ΦX174 might be the best-studied organism in all of history; no other phage is likely to appear in various databases *that* many times. It is totally reasonable that a large-scale genomic language model would have enough of ΦX174 to have its genome all but memorized. And indeed, Evo 2 did. Keep this in mind.

Okay, that's the models. Now let's talk about how they actually generated the phages.

Like LLMs, you have to give them a prompt to work from. The Evos were prompted at the start by inputting up to 11 of the first base pairs of ΦX174’s genome. Like a "okay, start out like this..."

Then there might have been one further prompt to get the models to produce phages like ΦX174. (Whether they actually did this and how well it worked is unclear to me.)

Click for details on this other weird "soft prompting" step; you can skip this

Basically, before pretraining, the authors went through the set of pretraining phages, and ranked all the genomes by how similar their sequences are to ΦX174. (Again, details of how this is measured are complicated and you probably don't need to think too much about it.) They added a **~** character to the start of each sequence that was over >95% similar, and other characters at lower levels of similarity. Then when they prompted the model, they'd add a **~** to the start of the prompt.

As far as I can tell, the only reason you'd do this is to indicate you want the result to be more like ΦX174. And I'm no expert, but naively, I'd expect this prompting to be really strong, because every other piece of genome data that Evo knows is just As and Gs and Cs and Ts - it's never seen a **~** anywhere else *except*at the start of ΦX174-like genomes!

...Now, the authors do also write *"Note that this soft-prompting strategy was not used for the final generation of generated phage candidates; however, the tokens “+~” were prepended to every prompt before generation."* (There was a **+** too, don't worry about that.)

I'm really unclear on what this sentence means. Prepending the +~ token *is*the soft-prompting strategy, right? So if you're doing that to *every* prompt, isn't that prompting the final generation as well? Or maybe they mean they used this **~** prompt up *until*they started generating the final candidates (presumably the ones they actually sequenced into real genomes, as opposed to the ones just studied computationally before) - but then, like, why? Wouldn't you want the virtual data and the physical examples to be produced via the same method? I sent the authors a question but didn't remember that I could, like, do this, until shortly before publishing, so sorry in advance if this turns out to have a totally sensible explanation.

Now they started generating digital phage genomes.

King et al don't write directly how many they generated for consideration; but you can stare at the charts in the paper and deduce that it was 55,000 each for Evo 1 and Evo 2, or 110,000 in total.

They narrowed this down by applying a bunch of filters to remove sequences. First were "quality control" filters, apparently removing generated genomes that seemed really unlikely to work. The filters were generally based around selecting phages similar to ΦX174:

* They only considered genomes that were similar in length to ΦX174 (4000-6000 base pairs).
* They only considered genomes that their automatic annotation programs decided had at least 7 proteins similar to known phage proteins.
* When it came to the part of the genome that represented the spike proteins – the bits on the outside of the virus that mostly control what kind of virus they attach to – they only considered sequences where the spike protein was >= 60% similar to ΦX174's.

(This one makes sense, since the researchers wanted their novel viruses to infect the same hosts that ΦX174 uses, and this was the easiest way to select for spike proteins that target a particular host. As far as I can tell, the annotations just didn’t have any information about the host organism. You would need some totally different system to otherwise specify the host.)

Also, for completeness's sake –

* [GC content](https://en.wikipedia.org/wiki/GC-content) is between 30% and 65%
* No genomes with parts where just one base pair was repeated in a row more than 10 times (I think this is a feature common in some genomes that might have been in the base model but that isn't common in phages, a sort of "bad habit" that might have been left in the training data)
* No genomes with a base pair character OTHER than G T A or C (surely we could have filtered this out earlier, but okay!)

Then, in an apparent effort to get LLM-produced phages that weren't literally identical to ΦX174, the researchers "individually applied any of three diversification filters" to rule out more genomes that were too similar:

* Genomes with "a ≤95% average amino acid identity (AAI) to natural proteins"
* Developing and using a system that "allowing us to remove sequences that too closely resembled the exact coding position architecture of ΦX174" (meaning, I think, genomes whose genes started and stopped at the exact same (or close) points as they did in ΦX174)
* Genomes with 10 or 12 predicted genes, as opposed to ΦX174's 11, OR
* Genomes where the order of genes seemed different from ΦX174 (AKA 10 or 12 gene synteny with ΦX174.)

So that's suggestive that they had major differences from , right? Like, "individually applied any of" has a little wiggle room but surely every candidate passed *one* of these -

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/eq7d0pttp7ltddt8pi0s)

- goddammit! What was the point of all that, then?

Okay, well, whatever.

NOW, King et al try to bring these hypothetical digital viruses into reality.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/xllrsxp7sg1rig3ujtzp)

King et al try to synthesize each of 302 genomes; 285 of them take (I assume just because there's a failure rate on really long DNA synthesis and they didn't bother retrying all of em. Fair.) Then they put all of them into ΦX174's host; *Escherichia coli* strain C. This is the final test to see if it made a virus: in a natural tiny bacteriophage, part of their lifecycle basically is just floating around in the host cell as a loose genome, so if you get the genome inside the host cell; it should start making a virus.

16 of these managed to complete the cycle; turning out to complete produce viable viruses with some appreciable E. coli killing ability. All of these viable phages were >98% similar to ΦX174, differing from the OG from some 1-75 amino acid changes.

And okay, I get that that the process is kind of random, but that's where I really start rolling my eyes.

In the poem analogy, it’s like: you have a giant LLM trained on the whole internet. Then you fine-tune the LLM on 15,000 poems, including 134 copies of Rime of the Ancient Mariner. And you ask it: “hey, tell me a long-ass poem about a guy who kills an albatross, that starts out with: 'it is an ancient Mariner, and he stoppeth one of three'." And the LLM is like, okay, listen to this one: there was this guy, but instead of the cross, the albatross around his neck was hung. And then you go on about how you’ve made an LLM that writes poetry. No, man, you made an LLM that knows Rime of the Ancient Mariner!

I guess there was some kinda interesting stuff. Some of the mutations it made did not have equivalents in natural phages. I mean, they were generally still pointmutations or little deletions or such - it wasn't inventing new proteins or anything. One synthetic phage, 63, had a small protein (J) that didn't match ΦX174's version, but it did match the J protein from a somewhat-distantly-related wild phage called G4. One of the synthetic phages, Evo 3392, had a run of like 500 base pairs that was quite different from ΦX174's. (I tried to see if it was also from a different phage but no dice. I also didn't try very hard, I just BLASTed it once.) In any case, choices *were* being made. Just... small ones, and not very many. I mean, many of the selections made by the researchers intentionally *stopped* it from doing anything particularly novel.

King et al tried to get more diversity out of the models to counteract this, but the most successful phages - the ones out of their 302 candidates that actually worked - were among the candidates that were most similar to natural phages:

> Viability tended to increase with sequence similarity to natural genomes, with as high as 46.2% of generated phages viable in the 98 to 100% sequence similarity range (∼100 mutations away) from their nearest natural genomes.
>
> page 2

# So like... why?

At this point, I’m unclear about why the researchers went with this research direction - basically recreating ΦX174 - at all. It would obviously be a bigger deal if the AI-generated phage were very different from an existing phage, right? And the researchers are clearly choosing to do this at multiple points. I see two possibilities:

* Maybe it was a biosecurity thing, making it more likely that the resulting phage would act like a well-controlled, well-understood phage.
* Maybe it’s out of necessity - they tried pretraining their model on all sorts of different phages, to get it to make some really novel viruses, and none of those ones were viable – so they tried other approaches next, and ended up heavily “templating” them on ΦX174. I suspect it’s closer to this one; because they used so many different strategies to make them more like ΦX174.

Anyway, given this, a lot of the hype around this seems to be misleading.

I also must mention that the paper is not always, like, *terribly* clear about what they did, when I think it would be pretty easy to be clear, and some parts that seem relevant aren't there.

Like, they spend a bit of time discussing how their filters applied to the 302 candidate phages they generated, and how their models performed there - for instance, we know that "*as much as 10.4% of Evo 1 generations and 17.2% of Evo 2 generations*" made it through at least one of the diversification filters, but it's never clearly stated which *bacteriophages that actually worked* passed which ones. You can work this out by squinting at the supplemental data but you really have to squint. At least some of them passed some filters. Definitely no viable phage passed the ">5% novel protein composition" filter. Weird that that information is so hard to find, right? I would say the viable phages made using this method is the most interesting part!

And, like, the fact that Evo 2 (supposedly the better model) did better in some of these steps but produced a much smaller number of candidate genomes isn't discussed. Like, that's unusual, right? Perhaps even interesting. But I don't know. Certainly avenues of research are restricted because synthesizing a ton of genomes is expensive. And for the rest, there's a limit on how much you can fit in one paper, or maybe I missed something, or maybe it's obvious if you understand decision theory.

Also, like, science writing is hard and most of it isn't good anywhere. The supplementary material is an impressive and informative 72 pages. Good for King et al.

...Now they did call the really similar original 2025 BioArxiv paper ["Generative design of novel bacteriophages with genome language models"](https://www.biorxiv.org/content/10.1101/2025.09.12.675911v1), and then drop the word 'novel' from the title of the very-similar 2026 Science version, for ["Generative design of bacteriophages with genome language models"](https://www.science.org/doi/10.1126/science.aec2657). Presumably because reviewers pointed this out. So they were angling for this. But at least they got it right by peer review. Drop the "novel", y'know? It's ~~cleaner~~ correcter.

But still, my god, the science journalism, it doesn't even mention how similar the new phages are to an existing phage. Even [Stanford's own 2026 write-up](https://news.stanford.edu/stories/2026/08/evo-2-ai-tool-e-coli-killer-bacteriophages) (some of the authors are from Stanford) says:

> Given just the barest snippet of ΦX174 DNA, Evo 2 will go to work writing novel genomes of new phages that kill bacteria [...]

and that's the closest we get to learning that the new phages are in some way based on ΦX174! Yeah, damn, I would say that in most ways they're based on ΦX174!

# Possible counterarguments addressed

TO BE FAIR, it’s… a little different from the poem analogy. In real life, you’re not allowed to write a poem that’s 98% similar to Rime of the Ancient Mariner and say it’s a different poem; in nature, that’s called “speciation” and it’s the only way to get new poetry.

While the ICTV doesn't really use this definition, the authors point out that under some views, viruses that are less than 95% genetically similar should be considered different species. Under this definition, sure, it looks like King et al made at least one new species (green arrow).

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/jwgsvfhpaukqdhqgqpz0)

Cool!

I just wanna point out that that's probably, like...

```
(100%-93%) x 5368 base pairs =
```

377 mutated base pairs. That is not that many. Maybe that's a new virus species, but since viruses are small, it only takes a few tweaks to make them 5% different. And some of the phages have just 80 mutations, out of 5,368 base pairs.

…But those other natural phages, the ones that the synthetic ones *are* most closely related to - well, some of them also part of that finetuning set of 15,000 phages! If they were, Evo had already seen them!

Let's talk about 1-50 alterations to the resulting protein. (We don't actually know what the lower bound is. It might be more than one. We just don't know that it isn't one.) The paper points out that the program *does way better than chance* -

> Previous work has shown that nonsynonymous substitutions have a ∼20% lethality rate in ΦX174 and that the remaining nonlethal mutations still result in an average fitness defect of ∼13%.  
>   
> [...]  
>   
> These results allowed us to estimate that the expected survival rate of mutated genomes would only be 2.3% on average for the generated genomes with <25 nonsynonymous mutations and close to 0.0% for higher mutational burdens.
>
> page 6-7

I.E. If Evo was just making random alterations, it would be really unlikely that all 50+ alterations would allow the virus to survive. And yet:

> The success rate of our tested genome designs was 60.0% (3/5) for genomes with up to 25 nonsynonymous mutations, 26.2% (11/42) for those with 25 to 50 non-synonymous mutations, and 14.3% (2/14) for those with 50 to 75 non-synonymous mutations. Most nonviable genomes contained well over hundreds of such mutations, making their survival probability extremely low.
>
> page 7

Okay, sure! Though vis-a-vis those numbers, I gotta point out: that quote is about those 302 specially-selected candidate genomes. Those were already separated out from *110,000 generated genomes* based in large part on proxies for how viable those genomes were expected to be - but sure, okay. It's not a random process. Good for them.

# Sidebar on genome similarity vs. protein similarity

By the way, the paper claims the phages were 93-98% similar. I said at the outset that they were 98%+ compositionally identical. Let's be clear; both of these are true; we're looking at the difference between *sequence similarities* (less similar) and *amino acid similarities* (more similar)*.*

"Huh?" Uh, so, quick primer on all life on earth: genomes (DNA and RNA) are long string of base pairs like A, G, C, and T/U. A line of 3 specific base pairs (called a codon) code for 1 amino acid. But there are only 22 major amino acids and 81 possible combinations of 3. So do all the extras do anything? Yeah, for one there are a couple specific extra "signals" - sets of 3 "start codons", as in, signalling "start reading here to make a protein", and "stop codons" - but for two, each amino acid can be coded for by *multiple* combinations of 3. Those different sets of 3 that make the same amino acid are called *synonymous* codons.

Here's a graph for the usual way RNA is turned into amino acids. Start at the middle and move out to spell out the codon. For instance, you can see that the codon GAC codes for the amino acid *Asp*, AKA asparaginine.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/AzcEtpdi5fxuqfdf7/uvwzp9m7o58uomyy4h39)

If you mutate GAC into GAT (or GAU in the RNA version), it still makes asparaginine. We call this a *synonymous mutation.* But if a mutation turns GAC into GAG, now it makes glutamic acid, and that part of the protein is gonna change! It's made of different stuff! It'll have different properties! The entire protein may behave differently, or even fail to do its old function at all. This is a *nonsynonymous* mutation.

So that's part of it - with synonymous mutations, you can make a lot of changes to the genome without affecting proteins. Especially if you're selecting (among this big pool of AI-generated ΦX174 mutants) for phages that are *more genetically distinct from* ΦX174 but **also** *still reproduce* - then you'd expect to find a lot of nonsynonymous mutations! It's one of the few changes you can make that *almost definitely* preserves the original, working version!

*I* could write a program that generates mostly-viable "new species" of ΦX174, and I don't know shit about neural nets. My program would just go through the genome by coding region and open reading frame, identify all the swappable third base pairs, and switch some of them out to make a synonymous codon.

(...A nonsynonymous mutation *can* have other effects. For one, the different nucleic acids have different physical properties, and different organisms seem to have different "optimal" nucleic acid ratios in their genomes. Nonsynonymous mutations can still affect this balance and maybe influence fitness. This is a pretty trippy think about genomics - like, imagine if you were writing but 60% of your letters had to be the kind made out of straight lines! But still, any nonsynonymous mutation is really not *as* big of a deal as synonymous mutations.[[3]](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#fn28lrz2zfgbo))

Despite the intro claim, I do mostly talk about genome similarity in this piece, as do King et al. Also, I don't know that anyone regularly talks about "compositional [protein] similarity" between things on the scale of organisms. In my defense: *okay, look, buster*. I didn't want to go here. But listen up: If you rewrite Rime of the Ancient Mariner but you use the modern American spelling of all the words instead of the 1798 British version, yes, a change has occurred, but *Rhyme of the Ancient Mariner* is still the same poem.

If the process generating the mutations was random, we'd expect the total number of mutations to be *proportional* to the number of nonsynonymous mutations - it's just a subset of DNA - but since we've established that the AI is *not* making random changes, I don't think you can get away with this. Fewer of the changes it makes are nonsynonymous. Synonymous mutations don't effect the structure or host range or strategy or medicinal potential of the virus. They are not the interesting part.

Also, King et al do use both metrics throughout their article, perhaps for rhetorical effect, so I will too.

---

So that's the deal. AI did not make new phages. AI made funky kinds of ΦX174. And it made changes that were novel (or at least not in the training data), but not very many of them, and the results were still really really similar to ΦX174. Probably the researchers couldn't have made a functional virus especially unlike any existing virus even if they really wanted to.

It'll happen one day, but not yet.

**Bonus:** While I was puzzling out what was important about the genome, I ran this post by Nova DasSarma, who used King et al's data and codebases and even briefly spun up an Evo 2 to run analysis. She and Claude produced [this tool for exploring the genomes from the paper.](https://claude.ai/artifact/XHfjJBV49kZ8uAfWnU4RL7) This tool is almost entirely AI work and writing, but I did find it useful in developing my thoughts, and if you know more about genomics or ML, you might get something interesting out of it. Share in the comments if you do!

## Coming up in the next part:

King et al then did some testing of the potential killing power (of bacteria - which is to say, the possible medical benefits) of these phages, including using mixtures of multiple phages at once. And later, quite recently at time of writing, a semi-related research group used a similar technology to make a phage which they used to treat a patient.

I will address this in depth in the next post, but suffice to say: I don’t think they did anything to suggest that the synthetic phages are more pharmaceutically powerful or interesting, vs. just using different existing phages.

1. **[^](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#fnref0tt7wn3997or)**

   Okay, actually they looked for the viral family *Microviridaes*, which is what it was called for many years, but shortly after or maybe around the time that King et al published, the mad wizards over at the International Committee on Taxonomy of Viruses [approved a proposal](https://ictv.global/taxonomy/taxondetails?taxnode_id=202503855&taxon_name=Microviricetes) saying that *Microviridaes* was way too diverse to be a family and that it should be bumped up a couple taxonomic ranks into being a class, which they now called *Microviricetes.* As far as I can tell, classifications anywhere that's been updated since then will just adjust accordingly and maybe add some intervening taxa categories to fill it out, so we should just treat everything that the paper says about the old family *Microviridaes* as being about the new class *Microviricetes*. Fucking viral taxonomy, y'all.  
     
   ...Actually, this isn't even that weird, this happens all the time in the rest of taxonomy. Frankly I'm just still salty about the thing where members of the same class might have no DNA sequences in common. Tiered subcategories of taxonomy for all organisms is kinda arbitrary but it might actually be the most valid with viruses for this reason. You couldn't get away with this genomic bullshit in a eukaryote.  
     
   We're made of *different* bullshit, thank you very much.
2. **[^](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#fnref9ewnnuc5o1)**

   I thought this was true, anyway, because of this one figure in [the article proposing](https://ictv.global/taxonomy/taxondetails?taxnode_id=202503855&taxon_name=Microviricetes) to reclassify the family Microviridaes as the class *Microviricetes*, but that was from a different dataset (that might have been more diverse than King et al's pretraining corpus) and might have been a totally different metric of "relatedness" anyhow, so like, whatever.
3. **[^](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#fnref28lrz2zfgbo)**

   Oh, and not to mention DNA that doesn't code for any protein at all. In, say, human DNA, this would be a major factor because lots of the human genome is like this (it often has a "function" in gene regulation or structure or whatever, but it has more "wiggle room" in terms of its exact sequence composition). ...But most of ΦX174's genome does code for proteins, so we can largely ignore it here.

  
  
[Discuss](https://www.lesswrong.com/posts/AzcEtpdi5fxuqfdf7/did-ai-synthesize-novel-viruses-not-really#comments)
