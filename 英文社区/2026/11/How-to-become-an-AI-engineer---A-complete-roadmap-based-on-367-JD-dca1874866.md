---
title: "How to become an AI engineer? - A complete roadmap based on 367 JD"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-11-28T10:57:08+08:00"
link: "https://discuss.huggingface.co/t/how-to-become-an-ai-engineer-a-complete-roadmap-based-on-367-jd/192752"
tags: ["AI工程师", "求职路线图", "367份JD"]
---

# How to become an AI engineer? - A complete roadmap based on 367 JD

作者分析367份中美加AI工程师招聘JD，构建127单元的开源学习路线图并统计技能提及率。

[阅读原文](https://discuss.huggingface.co/t/how-to-become-an-ai-engineer-a-complete-roadmap-based-on-367-jd/192752)

## 内容

I analyzed 367 AI Engineer job descriptions from 116 employers in China, the US and Canada, then built a learning roadmap from the keyword data. It’s open source, in English and Chinese.

How the roadmap was built:

• Collection: 104 descriptions reviewed line by line; 216 collected through the public Greenhouse, Ashby and Lever job APIs under documented screening rules; the Canadian sample expanded to 80.  
• Measurement: 39 skills and expectations matched with context rules (“cost” only counts when it refers to inference or token cost). Every share carries a 95% Wilson confidence interval and an employer-balanced check, so one company with many openings can’t skew the result.  
• Prioritization: topics ranked by mention frequency, then adjusted for what interviews test. Model internals appear in only 4% of North American descriptions but are a common interview topic, so they stay.  
• Structure: job duties mapped to capabilities, then to 127 units arranged in a prerequisite graph, so each route pulls in only the prerequisites it needs.  
• Calibration: time weights checked against Stanford CS329Z, CS336 and Chip Huyen’s AI Engineering; evaluation gets more time than its share of units.  
• Market context from official sources: BLS, Statistics Canada, the federal COPS projections and the New York Fed.  
• Reproducibility: scripts regenerate every chart and table, and CI checks every number and all 193 resource links on each push.

What the data says:

• 90% of North American descriptions ask for production delivery and 67% for evaluation; 18% mention fine-tuning.  
• All nine enterprise postings I broke down (Microsoft, Workday, RBC, Stripe, Databricks and others) require backend and system design.  
• Canadian postings ask more often than US ones for latency and cost work (49% vs 32%), observability (62% vs 49%) and security (64% vs 52%).  
• In Canada, postings requiring AI skills rose from 1.3% to 3.0% of all postings in one year, and AI Engineer tops LinkedIn’s 2026 list of the country’s fastest-growing jobs.

The repo includes 127 units with free primary resources, 17 labs, 4 capstone projects (two with runnable starter code) and 381 interview-style self-check questions.

Repository
[Yanyi-He/ai-engineer-roadmap](https://github.com/Yanyi-He/ai-engineer-roadmap)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/7/d/7d302c52f6353acbb84f81bebe16de63a246c3d1_2_690x344.png)

### [GitHub - Yanyi-He/ai-engineer-roadmap: An AI Engineer roadmap built from 367 real job...](https://github.com/Yanyi-He/ai-engineer-roadmap)

An AI Engineer roadmap built from 367 real job descriptions: 127 units, 17 labs, 4 capstones and 381 interview self-checks. 中英双语

If you hire for or work in AI engineering, I’d welcome corrections on what the roadmap still misses.

#AIEngineering #GenerativeAI #LLM #SoftwareEngineering #CanadaTech

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/how-to-become-an-ai-engineer-a-complete-roadmap-based-on-367-jd/192752)
