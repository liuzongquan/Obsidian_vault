---
title: "来自：https://t.co/c0J98gds7s"
source: "AI Will(@FinanceYF5)"
category: "人工智能"
score: 80
published: "2026-11-09T14:21:25+08:00"
link: "https://x.com/FinanceYF5/status/2119676716956451291"
tags: ["MoE训练手册", "Hugging Face", "80万GPU时"]
---

# 来自：https://t.co/c0J98gds7s

转述Hugging Face Thomas Wolf发布免费MoE训练手册，基于80万GPU小时实验回答专家数、路由与并行等问题。

[阅读原文](https://x.com/FinanceYF5/status/2119676716956451291)

## 内容

来自：[x.com/Thom\_Wolf/stat…](https://x.com/Thom_Wolf/status/2118432475730882627)

![Thomas Wolf](https://pbs.twimg.com/profile_images/2068682157451571200/_ZNKM_5E_normal.jpg)

Thomas Wolf@Thom\_Wolf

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

[🔗 View Quoted Tweet](https://x.com/Thom_Wolf/status/2118432475730882627)

💬0🔄1❤️1👀813📊1
