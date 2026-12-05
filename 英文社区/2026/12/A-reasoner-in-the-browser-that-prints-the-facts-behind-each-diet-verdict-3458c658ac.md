---
title: "A reasoner in the browser that prints the facts behind each diet verdict"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-12-05T23:31:23+08:00"
link: "https://discuss.huggingface.co/t/a-reasoner-in-the-browser-that-prints-the-facts-behind-each-diet-verdict/193188"
tags: ["本体推理", "TalkingDB", "饮食判定"]
---

# A reasoner in the browser that prints the facts behind each diet verdict

开发者在Hugging Face Space发布本体工作室，用328个概念的饮食本体推理并输出判定依据链。

[阅读原文](https://discuss.huggingface.co/t/a-reasoner-in-the-browser-that-prints-the-facts-behind-each-diet-verdict/193188)

## 内容

I put a small ontology studio on a Space: [TalkingDB Ontology Studio - a Hugging Face Space by TalkingDB](https://huggingface.co/spaces/TalkingDB/ontology-studio). Pick a diet lens (Vegetarian under FSSAI, Jain, Strict Jain or Vegan), ask about a food, and the reasoner answers with the chain of facts it used. 328 concepts, hand curated. A second reasoner agrees on 916 published verdicts: it stored 395, and flagged nothing for 521, which count as suitable. One ontology, our own evaluation. Code and limits: [talkingdb-benchmarks/ontology-studio at 13719d037372b1013885c2bc01b61b47a0be185c · TalkingDB/talkingdb-benchmarks · GitHub](https://github.com/TalkingDB/talkingdb-benchmarks/tree/13719d0/ontology-studio). Where does a chain read wrong to you?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-reasoner-in-the-browser-that-prints-the-facts-behind-each-diet-verdict/193188)
