---
title: "Introducing ExtractBenchPro: the most challenging benchmark for real-world document extraction.\n\nWe ..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 80
published: "2026-10-16T00:16:18+08:00"
link: "https://x.com/jerryjliu0/status/2110766726405411179"
tags: ["ExtractBenchPro", "文档抽取", "LlamaParse"]
---

# Introducing ExtractBenchPro: the most challenging benchmark for real-world document extraction.

We ...

LlamaIndex发布ExtractBenchPro文档抽取基准，称最前沿模型Value F1仅约58%且成本近每页1美元。

[阅读原文](https://x.com/jerryjliu0/status/2110766726405411179)

## 内容

Introducing ExtractBenchPro: the most challenging benchmark for real-world document extraction.  
  
We see a massive long tail of document complexity in terms of use cases brought on from our customers, that are completely unsolved from a price-performance standpoint. These include trial balances, well logs, canvass binders, site plan reviews, duty reconciliations, loss runs, and more.  
  
Most existing extraction benchmarks are saturated by the frontier models (our cheapest modes now score 93%+ on ExtractBench). So there is enormous economic value in building a complex extraction benchmark that reflects this long-tail of knowledge work.  
  
We spent a long time curating the most complex elements that we saw from real world extraction use cases:  
✅ Document conventions: containing legends or rules where the rest of the document should be interpreted  
✅ Density of internal jargon: specific definitions that must be cross-referenced within a doc  
✅ Aggregation and reasoning: beyond returning exact values on a page, infer values derived from aggregating multiple sources of information  
✅ Drawn relations: complex diagrams like procedures and circuits  
✅ Charts inside documents: read precise points within a chart  
✅ Long chart sheets: some data series like well logs cram all this data into an extremely long page  
  
Within the industries where document extraction is relevant, even small mistakes can have enormous negative impacts. Therefore our headline evaluation metric is based on perfect documents: the proportion of docs with perfect (100%) value f1 score.  
(Besides this we also measure value f1 and grounded f1)  
  
It’s an extremely hard task for even the latest frontier models to solve, topping out at ~58% or so in Value F1 score for Codex with Astra - which is quite good but extremely expensive (almost $1 per page!) Our LlamaParse agentic/agentic plus modes are 20-40% and cover the left side of the Pareto frontier, at price ranges that are feasible for full production use.  
  
ExtractBenchPro is available today as a website/technical blog, and also on Github and HuggingFace. Check it out!  
  
Blog: [llamaindex.ai/blog/introduci…](https://www.llamaindex.ai/blog/introducing-extractbench-pro)  
Website: [extractbenchpro.ai](https://www.extractbenchpro.ai/)  
Hugging Face: [huggingface.co/datasets/llama…](https://huggingface.co/datasets/llamaindex/ExtractBenchPro)  
Github (is ExtractBench): [github.com/run-llama/Extr…](https://github.com/run-llama/ExtractBench)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2110765298953682944/vid/avc1/1920x1080/BOJifRSfGEPFV9vY.mp4?tag=29)

[🔗 View on Twitter](https://x.com/jerryjliu0/status/2110766726405411179/video/1)

💬16🔄9❤️29👀1631📊24
