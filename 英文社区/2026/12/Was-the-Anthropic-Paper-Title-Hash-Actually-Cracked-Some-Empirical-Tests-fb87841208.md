---
title: "Was the Anthropic Paper-Title Hash Actually Cracked? Some Empirical Tests"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 60
published: "2026-12-02T18:52:09+08:00"
link: "https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some"
tags: ["Anthropic", "论文标题哈希", "承诺哈希"]
---

# Was the Anthropic Paper-Title Hash Actually Cracked? Some Empirical Tests

作者用经验测试评估Anthropic论文标题的无盐承诺哈希是否真被破解，或实为私下泄露。

[阅读原文](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some)

## 内容

*Epistemic status: not a cryptanalysis expert.*

An amusing side-plot to Anthropic's [recent CIRG incident](https://scottaaronson.blog/?p=10405) has been the publication of unsalted commitment hashes by two prominent crypto figures (Cardano founder [Charles Hoskinson](https://x.com/IOHK_Charles/status/2127217335815778703)[[1]](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fn-QqZjBFg3gcDNA8LJh-1) and applied cryptographer [Nadim Kobeissi](https://x.com/kaepora/status/2127365359837544675)[[2]](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fn-QqZjBFg3gcDNA8LJh-2)) which were [subsequently cracked](https://x.com/_mixy1/status/2127374724791697629)[[3]](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fn-QqZjBFg3gcDNA8LJh-3) to leak the title of the paper (or a close-enough variant, anyway) ~10.5 hours before the official announcement.

[Opinion](https://x.com/TheBlueMatt/status/2127434006983512411)[[4]](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fn-QqZjBFg3gcDNA8LJh-4) is [divided](https://x.com/DRMacIver/status/2127445173986632122)[[5]](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fn-QqZjBFg3gcDNA8LJh-5) as to whether this was a legitimate preimage recovery, or a dubious cover story used to launder a backchannel leak. While this is ultimately all a bit silly (the paper was less impactful than feared, the leak itself was fairly inconsequential, and the whole situation is trivially avoidable if one salts one's hashes) it has got people riled up.

I believe the balance of probability between these explanations comes down to two questions:

1. What is a reasonable estimate of the surprisal of the paper title, conditional on all the information available at the time?
2. Conditional on *N* bits of surprisal, could an expert armed with a frontier model and a GPU realistically recover a preimage within the ~10.5-hour window after Hoskinson's hash?

[ArthurB](https://x.com/ArthurB/status/2127481377826517022)[[6]](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fn-QqZjBFg3gcDNA8LJh-6) already posted a pretty good write-up, in which he prompted Claude Opus 5.5 to reason from first principles about the likely lattice-cryptography result, then teacher-forced the exact 126-character title (+ stop token) through a local Qwen3.5-35B-A3B model conditioned on each Opus rollout. Averaging the resulting probabilities gave **49.18 bits** of surprisal. I replicated his method, finding a surprisal of **57.13 bits** (I believe the ~8-bit gap is largely run-to-run Monte Carlo variance and minor quantization/inference differences with the local Qwen model). I was suspicious that his prompt was overly generous (i.e. benefitted too much from hindsight), so I ran some ablations.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796204368/lexical_client_uploads/ozagromgqdgo6ziiyop8.png)

As a baseline, I generated a version of Arthur's prompt adhering strictly to information public at the time of the first hash and removing the paper-title blueprint and the technical parenthetical. Under this version, surprisal is 88.0 bits, well outside the searchable regime, so clearly Arthur's prompt gives the model some help. I then added back only the paper blueprint, and I also held out one item at a time from the parenthetical.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796202992/lexical_client_uploads/czurrp0nnq6ct2598h31.png)

By far the most significant decrease in surprisal comes from adding the 4-slot title blueprint, which alone drops surprisal by **28.7 bits** (88.0 → 59.3 bits) even with zero technical jargon — which I think is a fairly reasonable thing for an attacker to include in a prompt without any privileged knowledge. The leave-one-out tests show moderate influence: dropping `"between polynomial and exponential"` costs +6.2 bits, dropping `"rank/parameter regime"` costs +5.7 bits, and dropping `"NIST PQC algebraic structures"` (while keeping `"Euclidean/quadratic-form"`) costs +17.0 bits by steering Opus away from cyclotomic rings. I leave it to the judgement of the reader whether an attacker could reasonably have included such detail in a prompt without the benefit of hindsight.

While this method of measuring surprisal is a pretty clever way to estimate the size of the search space, it is necessarily a post-hoc measure; you can only compute it if you already know the exact preimage. Whether a blind attacker can actually recover a preimage, conditional on ~50 bits of surprisal, is still another question. Although GPU hash-rates are fast enough to search that space in minutes to hours, sampling 249 strings directly from an LLM is clearly infeasible, so a more sophisticated distilled enumeration method is certainly needed.

Arthur shares a [proof-of-concept preimage generator](https://github.com/murbard/hoskison_preimage), estimating that it would recover the exact title in ~45 minutes on an RTX 3060. I note that the prompt he uses in his repo is slightly more generous than even the one in his tweet: his bulk-generation prompt explicitly asks for `"both single-family and compound 'A and B' lattice targets"` and `"7-word to 20-word titles"`, and his custom regex tokenizer splits hyphenated compounds cleanly so tokens like `"Quasi-polynomial"` and `"power-of-two"` can recombine.

I reproduced this as well using 16 × 100 Opus 5.5 titles per prompt and Arthur's exact Witten–Bell 4-gram compiler, and found that the specific details included in the prompt changed the feasibility of recovery drastically. Below, "bits" is the 4-gram surprisal −log₂ *P*(title), while the candidate count is its exact enumeration rank (the number of strings with cost ≤ the target) which is always smaller than 2^(surprisal) because most probability mass sits on lower-cost strings.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796202681/lexical_client_uploads/el0m3uqbuz8uz9netngi.png)

* **Blueprint only (no technical parenthetical):** Out of vocabulary (∞) — across 1,536 Opus titles, the word `"integral"` never appeared once, making recovery impossible with any GPU budget.
* **Arthur's tweet prompt (adapted to bulk):** In-vocabulary at **48.31 bits**, requiring **2.06 trillion candidates** (~19 hours on my RTX 4070 SUPER, or ~2.4 hours on an 8×4090 rig).
* **Arthur's GitHub prompt (adding** **`"compound 'A and B' lattice targets"`****):** Drops **5.05 bits** to **43.26 bits** and cuts search volume by **17×** to **121.6 billion candidates** (~1.1 hours on my RTX 4070 SUPER, or ~8 minutes on 8×4090s), a similar magnitude to his ~30B / 41.1-bit published corpus (which also mixed in Sonnet batches and reasoning rollouts).
* **Model sensitivity:** Swapping Opus 5.5 for GPT-6.2 Sol hit OOV even on Arthur's verbatim GitHub prompt (Sol never once generated `"Quasi-polynomial"` across 1,553 titles).

I additionally gathered a sample of cryptography papers published in Nov 2026 (i.e., after current frontier models' training cutoffs), held out the titles, and attempted to recover them using the same generator method with one fixed, paper-agnostic prompt generating ~1,500 candidate titles per paper (GPT 6.2 Sol; I hit my Claude code limit before running this). I separately measured the post-hoc surprisal of the titles under Qwen3.5-35B-A3B to confirm that they were in the same <50 bit regime:

| Post-Cutoff arXiv Paper (Nov 2026) | Qwen3.5 Surprisal | 4-Gram Search Outcome |
| --- | --- | --- |
| [VerfGraph: Efficient Zero-Knowledge Verifiable Graph Query Evaluation System](https://arxiv.org/abs/2611.04240) | 22.9 bits | **801.8B candidates** (48.0 bits) |
| [Brief introduction to post-quantum cryptography in industrial applications](https://arxiv.org/abs/2611.12479) | 29.9 bits | **∞** (OOV: `"Brief"`, `"introduction"`) |
| [Quantum Key Exchange from Public Quantum Money](https://arxiv.org/abs/2611.05985) | 35.0 bits | **8,591 candidates** (16.5 bits) |
| [Empirical Assessment of Post-Quantum Cryptography Adoption Status in TLS](https://arxiv.org/abs/2611.09707) | 47.5 bits | **∞** (OOV: `"Empirical"`) |
| [Empirical Study of Post-Quantum Cryptography Adoption Status in SSH Infrastructure](https://arxiv.org/abs/2611.09703) | 48.9 bits | **∞** (OOV: `"Empirical"`, `"Status"`) |

In **3 of 5** cases (29.9, 47.5, and 48.9 bits of surprisal), the generator corpus missed a single mundane word that appeared in the title (`"Brief"`/`"introduction"`, `"Empirical"`, `"Status"`), meaning that even with an infinite compute budget, the 4-gram DFA could never produce the preimage. In **1 case** (22.9 bits), the title was in-vocabulary but blew up to **48.05 bits / 801.8 billion candidates** (~8 hours on an RTX 4070 SUPER; a separate live GPU/OpenMP Sol agent also missed it after 685M checks). Only **1 of 5** (35.0 bits under Qwen3.5) collapsed into easy cracking range (**16.54 bits / 8,591 candidates** — ~0.3 milliseconds on GPU). Notably, that 35-bit title was ~100 million× easier to crack than the 23-bit title, showing how feast-or-famine blind 4-gram recovery is and how noisy post-hoc LLM surprisal is as a predictor of actual crackability.

So where does that leave us? On the first question, getting to a 50–60 bit surprisal ballpark *is* plausible without insider foreknowledge, if a skilled cryptographer knows to prescribe a clean 4-slot ePrint title structure to Opus 5.5. On the second question, however, I am unconvinced: without knowing the preimage, your generator missing even one word dooms you to infinity, and you get no feedback on which words are missing. Reproducing Arthur's ~1-hour search cost on the Anthropic title depended on both the technical parenthetical (to get `"integral"` in-vocab) and `"compound 'A and B' lattice targets"` (a 17× speedup over the prompt in his tweet).

Combining that fragility with the tight timeline (~10.5 hours from Hoskinson's hash and just 37 minutes after Kobeissi confirmed it wasn't RSA and posted a second SHA3-256 hash) I think a genuine blind crack was *technically possible* with strong compute and some luck, but on balance a backchannel leak (or at least a much richer private hint than what was made public) still looks more likely than not. As to whether the unsalted hashes were a deliberate cover-story to launder the leak, or just a simple oversight, I appeal to Hanlon's razor.

With all of that said, there may be a more sophisticated attack that I'm unaware of that changes the math (when consulted, the models offer "A smarter attacker could of course back off to a general English/crypto vocabulary or pool multiple models and prompts to avoid hard OOV cliffs." I don't have the inclination to test this right now.) If you can demonstrate such an attack, I'd love to see it!

Finally, for fun, I scraped a bunch of as-yet-unrevealed public prediction hashes from Twitter and tried to get frontier models to recover them by proposing candidates for the 4-gram generator, and actually cracked one: `@kona404`'s Nov 3, 2020 Election Day poll hash (`"my prediction of the number"`) turned out to be **`"5%"`** (verified SHA-256 `d1ce334b6a7f364b1e97ebb9e661f6d4cf6e20aa741aba4b8f198417aea18326`, found in 0.07s, somewhat trivial). I think this could make an interesting (if not very rigorous or repeatable) benchmark, given that most of the difficulty is in using contextual information about the author to build up a corpus of plausible guesses, the sort of fuzzy not-quite-verifiable skill that forms the sharp edge of the jagged frontier. If we see models start to crack a couple of the (retrospectively) easier ones, that'll be interesting. If we see a model crack all of them at once, then we can panic.

Code: [github.com/crabbixOCE/preimagebench](https://github.com/crabbixOCE/preimagebench)

1. **[^](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fnref-QqZjBFg3gcDNA8LJh-1)**

   **Charles Hoskinson (****`@IOHK_Charles`**, 2026-11-30 01:45 UTC) ([X](https://x.com/IOHK_Charles/status/2127217335815778703), [Wayback](https://web.archive.org/web/20261130014509/https://twitter.com/IOHK_Charles/status/2127217335815778703)): *"Just got a briefing on what everyone is terrified about. It's resolvable, but frustrating. The title of the paper is* *`cfbaf75b3a174da179befb0af94421f60a2cdfcf94b24ab1aa565978d6f335a4`*"
2. **[^](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fnref-QqZjBFg3gcDNA8LJh-2)**

   **Nadim Kobeissi (****`@kaepora`**, 2026-11-30 11:33 UTC) ([X](https://x.com/kaepora/status/2127365359837544675)): *"Feel free not to believe me! I've seen the entire result, and know it's real. You'll find out soon enough! Here's a SHA3 hash of the paper's title:* *`560296b35da4dc4add8104d573b5c479eb3c97c66b677a3513b5aaa6432aa387`*"
3. **[^](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fnref-QqZjBFg3gcDNA8LJh-3)**

   **Michael Debono (****`@_mixy1`**, 2026-11-30 12:10 UTC) ([X](https://x.com/_mixy1/status/2127374724791697629)): *"hello there 'Quasi-polynomial quantum algorithms for integral lattices and module lattices of small rank over power-of-two cyclotomic rings' is not false thanx to my close friend gemini for asking about it and my other close friend fable for working during the world cup final"*
4. **[^](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fnref-QqZjBFg3gcDNA8LJh-4)**

   **Matt Corallo (****`@TheBlueMatt`**, 2026-11-30 16:06 UTC) ([X](https://x.com/TheBlueMatt/status/2127434006983512411), [Wayback](https://web.archive.org/web/20261130160607/https://twitter.com/TheBlueMatt/status/2127434006983512411)): *"Yes, anyone with any cryptographic sense at all would have known posting an unsalted hash would immediately be reversed, but more broadly, the crazy rumors over the last week were allowed to go totally insane without any pushback for a paper that appears to have no immediate implication at all!"*
5. **[^](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fnref-QqZjBFg3gcDNA8LJh-5)**

   **David R. MacIver (****`@DRMacIver`**, 2026-11-30 16:50 UTC) ([X](https://x.com/DRMacIver/status/2127445173986632122)): *"I basically don't believe that anyone got the paper title by reversing a hash. They knew it from back channels and people posting a hash gave them plausible deniability to reveal it."*
6. **[^](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#fnref-QqZjBFg3gcDNA8LJh-6)**

   **Arthur B. (****`@ArthurB`**, 2026-11-30 19:14 UTC) ([X](https://x.com/ArthurB/status/2127481377826517022)): *"Monte Carlo averaging P(title | prompt) across the 16 runs gave ~49.18 bits (20.5 of which are just the words 'integral lattices'). In terms of raw GPU hashing, this is large but very feasible (<1 hr on 8x 4090s). Enumerating the strings is the hard part... Alternatively, they had been leaked the paper but laundered it as a found preimage :)"*

  
  
[Discuss](https://www.lesswrong.com/posts/dhdsbgL8kexMZZsLu/was-the-anthropic-paper-title-hash-actually-cracked-some#comments)
