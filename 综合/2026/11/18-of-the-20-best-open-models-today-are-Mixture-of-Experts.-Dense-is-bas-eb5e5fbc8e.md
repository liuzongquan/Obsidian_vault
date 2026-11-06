---
title: "18 of the 20 best open models today are Mixture-of-Experts. Dense is basically over.\n\nAnd yet the kn..."
source: "Thomas Wolf(@Thom_Wolf)"
category: "综合"
score: 85
published: "2026-11-06T03:57:15+08:00"
link: "https://x.com/Thom_Wolf/status/2118432475730882627"
tags: ["MoE训练手册", "800k GPU时", "路由设计"]
---

# 18 of the 20 best open models today are Mixture-of-Experts. Dense is basically over.

And yet the kn...

Hugging Face发布《Ultimate MoE Training Handbook》，基于80万GPU小时实验覆盖专家配置与路由等。

[阅读原文](https://x.com/Thom_Wolf/status/2118432475730882627)

## 内容

18 of the 20 best open models today are Mixture-of-Experts. Dense is basically over.  
  
And yet the know-how to train a good MoE still lives mostly in the heads of a handful of teams.  
  
So we spent 800k GPU hours running the experiments ourselves and wrote everything down. Super happy to finally release "The Ultimate MoE Training Handbook", free and open, organized around the questions training teams hit:  
- how many experts, how big, shared or not?  
- why is half my step spent in all-to-all, and how do I hide it?  
- why is my run 25x slower with no error in the logs?  
- softmax, sigmoid or sqrt(softplus) router, and why keep it in fp32?  
- aux loss or DeepSeek's loss-free bias?  
- upcycle a dense checkpoint or train from scratch?  
- can I serve with fewer experts per token than I trained with?  
  
⚠️ Warning: it's long (~70k words, budget a few days, sorry) but with 55 interactive figures, code you can run and numbers from our own runs.  
  
Read it here: [huggingface.co/spaces/hugging…](https://huggingface.co/spaces/huggingface/moe-blogpost)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2118429152424370176/vid/avc1/1080x1080/1w2-lbGlHJ7t-Axm.mp4?tag=29)

[🔗 View on Twitter](https://x.com/Thom_Wolf/status/2118432475730882627/video/1)

💬57🔄211❤️1635👀65249📊511
