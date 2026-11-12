---
title: "How do you teach an LLM a new document without it forgetting what it already knows? 📚 Check out Spe..."
source: "Stanford AI Lab(@StanfordAILab)"
category: "人工智能"
score: 82
published: "2026-11-13T03:58:46+08:00"
link: "https://x.com/StanfordAILab/status/2120969570731356415"
tags: ["SSD", "自蒸馏", "NeurIPS 2026"]
---

# How do you teach an LLM a new document without it forgetting what it already knows? 📚 Check out Spe...

斯坦福提出推测式自蒸馏SSD，学生模型主导生成、教师按需接管，训练token减少38-69%且遗忘更少。

[阅读原文](https://x.com/StanfordAILab/status/2120969570731356415)

## 内容

How do you teach an LLM a new document without it forgetting what it already knows? 📚 Check out Speculative Self-Distillation, a#NeurIPS20266 paper from [@talaei\_shayan](https://x.com/talaei_shayan), [@chewing\_a\_gum](https://x.com/chewing_a_gum), [@ckodser](https://x.com/ckodser) and [@Azaliamirh](https://x.com/Azaliamirh)'s group. The student writes, and the teacher steps in only where it matters.

![Shayan Talaei](https://pbs.twimg.com/profile_images/2098659305532858368/Xy-b_xW5_normal.jpg)

Shayan Talaei@talaei\_shayan

Introducing Speculative Self-Distillation (SSD, NeurIPS 2026), which pushes the accuracy–efficiency–forgetting frontier of self-distillation.  
  
In SSD, student and teacher (the same model with additional information) write the rollouts together. Like a private tutor, the teacher lets the student write and takes over only when the student drifts too far. As a result, SSD trains on rollouts that stay as close to the student's own writing (on-policy) as possible while the teacher keeps them on track.  
  
📉 38–69% fewer training tokens than on-policy, matching its accuracy  
⏱️ Reaches on-policy accuracy in ~130 vs ~414 min (Science Q&A)  
🧠 Forgets less in a stress test: −1.4 vs −4.5 points for on-policy

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2120956852355977216/vid/avc1/1920x1080/vR5vWqkB_HYH53JG.mp4?tag=29)

[🔗 View on Twitter](https://x.com/talaei_shayan/status/2120958672071500216/video/1)

[🔗 View Quoted Tweet](https://x.com/talaei_shayan/status/2120958672071500216)

💬1🔄2❤️5👀769📊2
