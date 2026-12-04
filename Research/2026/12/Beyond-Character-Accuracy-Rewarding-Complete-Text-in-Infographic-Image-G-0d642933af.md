---
title: "Beyond Character Accuracy: Rewarding Complete Text in Infographic Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05535"
tags: ["InfoNet", "信息图生成", "文本合规"]
---

# Beyond Character Accuracy: Rewarding Complete Text in Infographic Image Generation

论文提出TextFulfill奖励与InfoGraphBench，InfoNet把图级文本合规率提升至37.5%和35%。

[阅读原文](https://arxiv.org/abs/2612.05535)

## 内容

arXiv:2612.05535v1 Announce Type: new
Abstract: Reliable infographic generation requires each requested text item to be rendered exactly as specified, with the correct number of occurrences and no extra text. Yet high character-level scores can conceal failures to meet these requirements in individual images. We propose TextFulfill, a post-training reward that combines character-level accuracy, exact text-item completion with equal weight per item, and image-level text compliance. It prioritizes fully compliant outputs while providing graded feedback for partial progress. We also introduce InfoGraphBench, which comprises 200 paired Chinese-English functional-page scenarios. Its evaluation protocol measures character-level matching (NCM-F1), exact text-item completion (NSEM), and image-level text compliance (NIEC) separately. We combine TextFulfill with style and palette rewards to post-train SenseNova-U1.5, yielding InfoNet, which raises the image-level text compliance rate on InfoGraphBench from 31.25% to 37.50% for Chinese prompts and from 22.50% to 35.00% for English prompts. InfoNet also achieves leading or competitive results on every reported metric across seven public text-rendering benchmarks, supporting the approach's effectiveness in diverse text-rendering settings, including dense layouts and bilingual long text. Controlled reward comparisons and ablations demonstrate the benefit of explicitly rewarding image-level text compliance, and experiments on additional generation backbones support the transferability of TextFulfill.
