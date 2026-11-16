---
title: "Parsing forms is a hard problem, whether with specialized OCR or frontier models.\n\nThere is no stand..."
source: "Jerry Liu(@jerryjliu0)"
category: "综合"
score: 80
published: "2026-11-17T00:45:48+08:00"
link: "https://x.com/jerryjliu0/status/2122370561682907447"
tags: ["ParseBench-2", "表单解析", "LlamaIndex"]
---

# Parsing forms is a hard problem, whether with specialized OCR or frontier models.

There is no stand...

LlamaIndex发布ParseBench-2表单数据集，含30国244套政府表单600页、2万标注字段，并设计按严重度加权的评测指标。

[阅读原文](https://x.com/jerryjliu0/status/2122370561682907447)

## 内容

Parsing forms is a hard problem, whether with specialized OCR or frontier models.  
  
There is no standardization across various form templates. There are multiple form elements (e.g. checkboxes, signatures, text fields) that need to be represented in various ways. A good parser needs to both extract empty/filled form values along with exact bounding boxes.  
  
We’ve spent time carefully crafting a forms dataset within ParseBench-2. It consists of 600 pages from 244 government form templates across 30 countries, with 20K annotated fields (text, checkboxes, signatures).  
  
We also designed a forms metric that’s weighted by severity policies, like the following:  
- Blank fields have to stay blank  
- Formatting changes cost nothing  
- A lost signature counts 5  
- A wrong number costs min 10  
  
Different form extraction use cases will prioritize different errors more, and we encourage you to tune your own severity policies for form parsing.  
  
More details in our blog / tech report: [llamaindex.ai/blog/introduci…](https://www.llamaindex.ai/blog/introducing-parsebench-v2)  
Benchmark: [parsebench.ai](https://www.parsebench.ai/)  
Available on Hugging Face! [huggingface.co/datasets/llama…](https://huggingface.co/datasets/llamaindex/ParseBench-2)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2122370387505983488/vid/avc1/1920x1080/Z3UYA6kcJ6nyA-nv.mp4?tag=29)

[🔗 View on Twitter](https://x.com/jerryjliu0/status/2122370561682907447/video/1)

💬2🔄0❤️11👀664📊4
