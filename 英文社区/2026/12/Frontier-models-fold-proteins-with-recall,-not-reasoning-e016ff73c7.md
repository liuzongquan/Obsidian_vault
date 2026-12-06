---
title: "Frontier models fold proteins with recall, not reasoning"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 80
published: "2026-12-06T11:04:33+08:00"
link: "https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning"
tags: ["蛋白质折叠", "记忆vs推理", "前沿模型"]
---

# Frontier models fold proteins with recall, not reasoning

LessWrong 文章认为前沿模型预测蛋白质结构主要依赖训练数据记忆而非推理，据此质疑其取代专用模型的说法。

[阅读原文](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning)

## 内容

Recently, many people on twitter have been talking about generalized models – i.e., our favorite frontier reasoning models – overtaking specialized models like AlphaFold.[[1]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnf4thq824vbr) This, to my knowledge, started with Rowan’s inverse-folding with LLMs[[2]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fntpe7uvotws) and went appropriately viral after releases from both Anthropic and OpenAI showing protein structure prediction capability seemingly inherent to LLMs.[[3]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fn5g2rug5ovmf) A third party benchmark recently showed that, given identical scenario to early CASP competitions, frontier models beat the best automated methods of the time.[[4]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnv8s2l8ewaw) 

People have been generalizing this into a calling of the death of specialized models.[[5]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnjm93uqgqkus) But it seems that the recent models have been trained on large swaths of biological data[[6]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnbp8mf51vmqk) and questions of memorization have been brought up by many[[7]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnarh40rym1vj).

It turns out that, a few months ago when I first got LSVP access[[8]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnonhvpdx7bi), one of the first things I tried was testing whether Mythos (5.1 at the time) could fold proteins in the same way that a human expert could. I used significantly stronger controls here, including monitoring for memorization in the reasoning approach. My goal was to see if frontier models could generalize a kind of physical reasoning to fold proteins from first principles – perhaps even gaining accuracy on proteins your traditional structure prediction models suffer with. In particular, as de novo capabilities saturate the limit of natural sequence distribution, we sorely lack proper oracles for evolution-free protein structure prediction. From a more sobered perspective, biological design capability is a significant concern when it comes to general capability of AI.

I find that Mythos 5.1 cannot reason about protein folding, and instead the apparent performance is through memorization plus some heuristics about local structure. Mythos 5.2, which is touted to be a large capability increase, does not perform better. To be clear, I think that this is still impressive; it can be argued that basically all deep learning models are also querying and memorizing, and that human experts would also rely on similar methods. But it seems that the general protein folding problem is still intelligence-hard.

To construct our stricter dataset and evaluation, I selected proteins from after the model’s training cutoff (with additional 40% sequence clustering), with an optional reference set of ~1,800 proteins. I also tested removing proteins similar to the query protein from those, about ~40 relatives (TM-score > 0.45). I compare to Boltz-2 and ESMFold2. All structures are passed in encoded in text with topology and contacts.

I first find that Mythos performs well on the secondary structure level. It labels each residue as helix, strand or coil with 79% accuracy, against 94% for ESMFold2 and 97% for Boltz-2; this is comparable to specialized secondary structure prediction models. This performance is memorization agonistic. Addition of context structures only marginally helps, and in most cases where it goes, this is concentrated in a few structure relatives.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796524055/lexical_client_uploads/banflq1c2fs9gbfkqbd3.png)

Unfortunately, the ability of Claude to predict secondary structure is where the memorization-free capability ends. To evaluate this, we asked Claude to predict contacts. As a surrogate for geometry optimization, these contacts were passed into MSA-free Boltz-2 as contact restraints; I considered this the most favorable defensible condition for augmentation. Only 42% of Mythos's top-ranked long-range contacts are real, against 86% for ESMFold2 and 92% for Boltz-2, and they did not improve the prediction: mean TM-score was 0.68 with them and 0.69 without. Evaluating with a random subset of the same number of true contacts increased to 0.81. These results are remarkably similar to Dream Folding Bench’s closed-book evaluation – remarkable because they gave their agents significantly more resources, tools, and time than I did, suggesting that perhaps those additions don’t help the models much.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796524055/lexical_client_uploads/fgrwjoyj92ae28hgaqkm.png)![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796524057/lexical_client_uploads/zhrrnewofk3feriaiays.png)

When shown a candidate structure from the MSA-free Boltz-2, and asked to correct it, Mythos endorsed or adjusted it without improving it. In fact, even in taking the best performing in 14 trials per protein, Claude-proposed contacts did not increase accuracy much on a subset of proteins Boltz-2 fails to predict well. Following up on this, if Mythos couldn’t propose contacts, perhaps it could judge candidate sets of structures.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796524057/lexical_client_uploads/oyoqbwtii0aotyjgm6ee.png)

Here, I evaluate Mythos 5.2 in a few different scenarios, all of which are “pick best of 2 candidates.” In scenarios where one fold is correct, Claude performs admirably, but so does the Boltz-2 confidence metric (hidden from Claude, it’s a perfect ranker) and simple baselines like counting structured residues (70%). When both folds are bad and Claude is tasked with picking the less bad one (e.g. in an optimization loop) it gets 7 of 8 where it named the fold family and 6 of 17 where it doesn’t recognize – recall again. Providing a set of scored example pairs doesn’t clearly help.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796524058/lexical_client_uploads/x1vzsfudo0ar5mypyn1m.png)

Ok, so what? Overall, to me, the takeaway is that while LLMs are probably superhuman at orchestration of specialized models (and the orchestration of human-mimic reasoning) they don’t have any kind of inherent capability to overcome the fairly important limitations of those models (at least yet). That is, it hasn’t really understood how proteins fold above any kind of baseline. To me, this speaks to data-hard limitations propagating to otherwise potentially superhuman intelligence – without better intrinsic data, can we really improve out of distribution cases even in the limit of intelligence? Yudkowsky's 2008 takeover sketch[[9]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fn2ffcalbrytv) involves ASI solving the protein folding problem; the premise implicitly being that intelligence replaces experiment. Previously, I argued that interaction with the real world surfaces significant attack surfaces against nascent ASI[[10]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fn9h090blys0w) – experiments are always the bottleneck, and I disagree, as have others[[11]](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnou7bn831ij), that ASI is capable of making these leaps through reasoning alone. Overall, although no doubt impressive, it seems like these “intrinsic capabilities” of models are inherently specialized (i.e., heuristics which seem unlikely to generalize) – and worse than special models. It’s always a danger to bet against the bitter lesson, but in this case I do think that if general models beat specialized models, it will not be the benefit of advances in training but in training data – and that’s something we’re able to control.

---

Supp figure: 5.2 and 5.1 look the same

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796524059/lexical_client_uploads/glf0gsxolgefgxfoaebb.png)

1. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnreff4thq824vbr)**

   Nature (@Nature), “Watch out, AlphaFold: Claude and ChatGPT’s new biology skills wow scientists,” X, Nov 29, 2026, <https://x.com/Nature/status/2127079141442826347> ; BioTender (@Junioryu136689), X, Nov 28, 2026, <https://x.com/Junioryu136689/status/2126818999774404986> ; SciTech Era (@SciTechera), X, Nov 30, 2026, <https://x.com/SciTechera/status/2127320980758593566>
2. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnreftpe7uvotws)**

   Ishaan Ganti (@ishaanganti), X, Oct 7, 2026, <https://x.com/ishaanganti/status/2107945282604302508>
3. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnref5g2rug5ovmf)**

   Anthropic, “Introducing Claude Fable 5.2 and Claude Mythos 5.2,” Nov 9, 2026, <https://www.anthropic.com/claude-fable-and-mythos-5-2> ; Claude (@claudeai), X, Nov 9, 2026, <https://x.com/claudeai/status/2119867126613954736> ; OpenAI (@OpenAI), X, Nov 24, 2026, <https://x.com/OpenAI/status/2125334383490105601> ; OpenAI, “GPT-6 as a Universal Foundation Model for Protein Biology: Beyond Specialized Models,” Nov 24, 2026, <https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf>
4. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnrefv8s2l8ewaw)**

   Yanshuo Chen (@AFISH0320), X, Nov 27, 2026, <https://x.com/AFISH0320/status/2126433912175960254> ; Tong Zheng et al., “Dream-Folding-Bench: Can Coding Agents Fold Proteins on Their Own?” arXiv:2612.05675, Dec 3, 2026, <https://arxiv.org/abs/2612.05675>
5. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnrefjm93uqgqkus)**

   Kejun Ying (@KejunYing), X, Nov 28, 2026, <https://x.com/KejunYing/status/2126801923714285609>
6. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnrefbp8mf51vmqk)**

   Xinming Tu (@TuXinming), X, Nov 17, 2026, <https://x.com/TuXinming/status/2122737418864664618> ; Xinming Tu (@TuXinming), X, Dec 4, 2026, <https://x.com/TuXinming/status/2128940104781885727> ; Sergey Ovchinnikov (@sokrypton), X, Nov 18, 2026, <https://x.com/sokrypton/status/2122929243260608651> ; Sergey Ovchinnikov (@sokrypton), X, Nov 20, 2026, <https://x.com/sokrypton/status/2123588030158004734>
7. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnrefarh40rym1vj)**

   Will Hua (@itswillhua), X, Nov 29, 2026, <https://x.com/itswillhua/status/2126829308476117482> ; Fang Wu (@WUFang40615703), X, Nov 29, 2026, <https://x.com/WUFang40615703/status/2127126747175076122> ; Devon Cayer (@devcayer), X, Nov 30, 2026, <https://x.com/devcayer/status/2127538446780527098> ; Masakazu Sekijima (@m\_sekijima), X, Dec 2, 2026, <https://x.com/m_sekijima/status/2127948300813025660> ; Verycore (@Verycore\_io), X, Dec 2, 2026, <https://x.com/Verycore_io/status/2128035962013811167> ; Evgeny Kirilin (@EvgenyKirilin), X, Dec 2, 2026, <https://x.com/EvgenyKirilin/status/2128129365385069005> ; Flopsi (@florian\_marty), X, Dec 4, 2026, <https://x.com/florian_marty/status/2128916135085048084> ; Frank (@frankray11199), X, Dec 5, 2026, <https://x.com/frankray11199/status/2129051375288143897> ; BioAI Frontier (@BioAIFrontier), X, Dec 5, 2026, <https://x.com/BioAIFrontier/status/2129063238792806521> ; Yanshuo Chen (@AFISH0320), X, Dec 1, 2026, <https://x.com/AFISH0320/status/2127907031478608241>
8. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnrefonhvpdx7bi)**

   Anthropic, “Introducing the Life Sciences Verification Program,” <https://www.anthropic.com/news/life-sciences-verification-program>
9. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnref2ffcalbrytv)**

   Eliezer Yudkowsky, “Artificial Intelligence as a Positive and Negative Factor in Global Risk,” in Global Catastrophic Risks, Oxford University Press, 2008, <https://intelligence.org/files/AIPosNegFactor.pdf>
10. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnref9h090blys0w)**

    “We can still win against ASI (maybe),” LessWrong, Nov 17, 2026, <https://www.lesswrong.com/posts/QWvnBdmjQ9brefdFG/we-can-still-win-against-asi-maybe>
11. **[^](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#fnrefou7bn831ij)**

    titotal, “Could a superintelligence deduce general relativity from a falling apple? An investigation,” LessWrong, Apr 23, 2023, <https://www.lesswrong.com/posts/ALsuxpdqeTXwgEJeZ/could-a-superintelligence-deduce-general-relativity-from-a> ; Eliezer Yudkowsky, “That Alien Message,” LessWrong, May 22, 2008, <https://www.lesswrong.com/posts/5wMcKNAwB6X4mp9og/that-alien-message>

  
  
[Discuss](https://www.lesswrong.com/posts/u28kGyDTnA8kGvpjW/frontier-models-fold-proteins-with-recall-not-reasoning#comments)
