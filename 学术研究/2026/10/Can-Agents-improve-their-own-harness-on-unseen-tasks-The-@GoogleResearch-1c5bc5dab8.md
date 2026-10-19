---
title: "Can Agents improve their own harness on unseen tasks? The @GoogleResearch team released Harness², a ..."
source: "Philipp Schmid(@_philschmid)"
category: "学术研究"
score: 80
published: "2026-10-19T19:58:08+08:00"
link: "https://x.com/_philschmid/status/2112151309365268955"
tags: ["Harness²", "Google Research", "Gemini 3.5 Flash"]
---

# Can Agents improve their own harness on unseen tasks? The @GoogleResearch team released Harness², a ...

Google Research发布Harness²框架，让Agent在冻结模型下自改harness，Gemini 3.5 Flash在三个基准提升。

[阅读原文](https://x.com/_philschmid/status/2112151309365268955)

## 内容

Can Agents improve their own harness on unseen tasks? The [@GoogleResearch](https://x.com/GoogleResearch) team released Harness², a framework that allows improve an harness around a frozen model.  
  
How it works:  
1️⃣ Agent runs the base harness on each task to record a baseline trajectory  
2️⃣ Editor agent inspects the trajectory, drafts 2 candidate edits (SI, Skills, hooks,….), and runs both.  
3️⃣ Composer agent diffs the new trajectory against the baseline, merges edits that fixed failures (within a cap), and runs the final harness.  
4️⃣ Reflector agent logs verified lessons into file and saves the winning components to a library for future tasks to pull on demand.  
  
Results:  
- 💡 Gemini 3.5 Flash +8.4 on WorkBuddy-Bench and +7.5 on JobBench.  
- 🛠️ Skills and scripts drive ~50% of edits; dropping skills costs 5.3 pts.  
- 📚 Gemini 3.5 Flash improves on all 3 benchmarks when editing its own harness.  
  
Pape[arxiv.org/abs/2610.14224](https://arxiv.org/abs/2610.14224)GI0  
Cod[github.com/google-researc…](https://github.com/google-research/harness2)M9s

![Tweet Image](https://pbs.twimg.com/media/HU_eGU8XYAAboT7.png)

💬13🔄2❤️24👀1391📊15
