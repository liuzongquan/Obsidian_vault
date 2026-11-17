---
title: "One of the hardest parts about building any benchmark that measures high-dimensional output is makin..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 78
published: "2026-11-18T02:21:27+08:00"
link: "https://x.com/jerryjliu0/status/2122757020801814613"
tags: ["ParseBench-2", "文档解析", "LLM评审"]
---

# One of the hardest parts about building any benchmark that measures high-dimensional output is makin...

Jerry Liu介绍文档解析评测的设计取舍，ParseBench-2按6个维度和330个场景加权，DPP则以140条规则和516项检查进行LLM评审。

[阅读原文](https://x.com/jerryjliu0/status/2122757020801814613)

## 内容

One of the hardest parts about building any benchmark that measures high-dimensional output is making it granular, while also being aligned with human preferences. This especially holds true for document parsing.  
  
Granularity is helpful because it lets you more precisely encode human preferences. Within document parsing, there are many categories of errors across various document dimensions: chart errors, table errors, form errors, layout errors, and more.  
  
Granularity also enables customization - it lets you better choose the dimensions you care about the most and weigh them more heavily.  
  
You can have a granular benchmark using either deterministic metrics or LLM as a judge; they’re not mutually exclusive:  
1️⃣ Deterministic: ParseBench-2 splits parsing into 6 dimensions and 330 test scenarios. Each dimension is weighed by human-defined severity (a wrong digit should cost 10+ pts, extra HTML markup costs 0).  
2️⃣ LLM as a judge: You can also define granular metrics where each one is measured by LLM as a judge. Our Document Parsing Protocol (DPP) has a comprehensive taxonomy of 140 rules / 516 written checks, each codified by a judge prompt!  
  
Building a benchmark that is granular but aligned is challenging. There’s no free lunch; neither ParseBench-2 nor DPP are ‘perfect’, but they do make an honest effort in advancing every criteria.  
  
We’re shipping a lot more iterations here. Keep your eyes peeled!  
  
ParseBench-2: [parsebench.ai](https://www.parsebench.ai/)  
Document Parsing Protocol: [parseprotocol.com](https://www.parseprotocol.com/)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2122756863712428032/vid/avc1/1920x1080/XhPUVU1jLnaHKeKV.mp4?tag=29)

[🔗 View on Twitter](https://x.com/jerryjliu0/status/2122757020801814613/video/1)

💬2🔄1❤️6👀304📊3
