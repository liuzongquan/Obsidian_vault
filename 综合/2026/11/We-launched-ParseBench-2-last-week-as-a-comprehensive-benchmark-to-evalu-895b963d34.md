---
title: "We launched ParseBench-2 last week as a comprehensive benchmark to evaluate all dimensions of docume..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 83
published: "2026-11-17T08:51:38+08:00"
link: "https://x.com/jerryjliu0/status/2122492826172952734"
tags: ["ParseBench-2", "文档解析", "Metric Lab"]
---

# We launched ParseBench-2 last week as a comprehensive benchmark to evaluate all dimensions of docume...

LlamaIndex发布ParseBench-2文档解析基准，新增可自定义权重与严重度的Metric Lab。

[阅读原文](https://x.com/jerryjliu0/status/2122492826172952734)

## 内容

We launched ParseBench-2 last week as a comprehensive benchmark to evaluate all dimensions of document parsing: reading order, formatting, tables, charts, forms, and visual grounding.  
  
While we strive to create some standardization, it's very clear that not everyone weights the same errors equally:  
- If you're dealing with backoffice paperwork, you probably don't care about charts, and mostly care about tables and forms  
- If you're not dealing with legal documents, you likely don't care about precise formatting.  
  
Also, you may care about different severities differently. By default we penalize "severe" errors by 10 points out of 100, but for instance if getting dollar values wrong is catastrophic, you can turn the slider way up.   
  
Introducing the ParseBench-2 Metric Lab: it's a simple interface where you can define how much you care about different evaluation metrics, and how you weigh different severities. Once you've settled on a dimension, you can export the policy JSON, so that you can use it on evaluations over your own documents!   
  
Come check the Metric Lab out: [parsebench.ai/lab/index.html](https://www.parsebench.ai/lab/index.html)  
  
For more information on the benchmark itself and overall methodology, come check it out here: [llamaindex.ai/blog/introduci…](https://www.llamaindex.ai/blog/introducing-parsebench-v2)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2122492725421600768/vid/avc1/1920x1080/POnc39LT89Rg_V3B.mp4?tag=29)

[🔗 View on Twitter](https://x.com/jerryjliu0/status/2122492826172952734/video/1)

![LlamaIndex 🦙](https://pbs.twimg.com/profile_images/1967920417760251904/0ytfduMQ_normal.png)

LlamaIndex 🦙@llama\_index

The best parser depends on your documents.  
  
A team parsing insurance claim forms and a team parsing earnings decks need different things. One relies on forms and tables, while the other relies on charts.  
  
Metric Lab in ParseBench lets you rank parsers by what matters to your team:  
  
→ Weight the categories you care about: tables, charts, forms, text  
  
→ Set how much a critical, major or minor error costs  
  
→ Watch all 19 parsers re-rank live in your browser  
  
Start from a default profile or build your own.

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2122421762566823938/vid/avc1/3840x2160/XPHbye7yTrFQKIhI.mp4?tag=29)

[🔗 View on Twitter](https://x.com/llama_index/status/2122422794361377268/video/1)

[🔗 View Quoted Tweet](https://x.com/llama_index/status/2122422794361377268)

💬1🔄0❤️3👀663📊1
