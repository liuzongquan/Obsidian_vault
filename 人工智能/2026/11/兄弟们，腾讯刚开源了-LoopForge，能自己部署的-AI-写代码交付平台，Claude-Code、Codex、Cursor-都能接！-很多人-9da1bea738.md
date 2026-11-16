---
title: "兄弟们，腾讯刚开源了 LoopForge，能自己部署的 AI 写代码交付平台，Claude Code、Codex、Cursor 都能接！\n\n很多人以为 AI 写代码的瓶颈在模型，写得不够好。\n腾讯在发..."
source: "Berryxia.AI(@berryxia)"
category: "人工智能"
score: 82
published: "2026-11-17T00:11:36+08:00"
link: "https://x.com/berryxia/status/2122361955453452651"
tags: ["LoopForge", "腾讯开源", "编码Agent"]
---

# 兄弟们，腾讯刚开源了 LoopForge，能自己部署的 AI 写代码交付平台，Claude Code、Codex、Cursor 都能接！

很多人以为 AI 写代码的瓶颈在模型，写得不够好。
腾讯在发...

KOL详解腾讯开源的LoopForge：MIT协议自托管AI交付平台，计划/编码/审阅/测试分属不同Agent，以退出码为门禁并支持回写SOP自进化。

[阅读原文](https://x.com/berryxia/status/2122361955453452651)

## 内容

兄弟们，腾讯刚开源了 LoopForge，能自己部署的 AI 写代码交付平台，Claude Code、Codex、Cursor 都能接！  
  
很多人以为 AI 写代码的瓶颈在模型，写得不够好。  
腾讯在发布帖里的原话正好反过来：代码从来不是瓶颈，交接才是。  
  
让 Agent「修个 bug」，跑一次靠运气：可能跳过计划，忘了测试，自己审自己的代码，跑到一半停了也没人发现。  
  
LoopForge 的做法是把团队的交付流程写成 SOP，让 Agent 在云端按流程循环跑：  
  
① 角色分开：计划、写代码、审代码、测试是四个不同的 Agent，写的人不审。  
  
② 脚本说了算：编译和测试过没过，看退出码，不听 Agent 自己说「好了」。  
  
③ 人来签字：关键节点停下来等你批，可以打回到任意一步重做。  
  
④ 自己进化：官方说每次运行会打 0 到 100 分，复盘哪里出了问题，把改进建议写回 SOP，你审过再应用  
  
执行的 Agent 可以换，README 里列了十个：CodeBuddy、Codex、Claude Code、OpenCode、Cursor CLI、Kimi Code、DeepSeek Harness 等。  
  
MIT 协议，代码和密钥都留在你自己的服务器上。  
  
不想搭服务器的，还有个本地版，在项目里跑一行：  
  
npx -y loopforge-cli[@latest](https://x.com/latest) install claude  
  
装完在 Claude Code 里用 /start-devflow 加需求就能走内置流程。  
  
说实话，需要注意的几点：  
  
· 平台版要 Docker，模型的 key 要你自己出  
· 对话工作台目前只有中文，管理页面是中英双语  
· 现在还是 v0.3 版本；那个 0 到 100 分的自我进化，README 里没写细节，以发布帖为准  
  
我的看法：一个人用 Claude Code 写代码的，先装本地版试试；  
团队里已经好几个人在用 Agent 写代码、又管不住质量的，平台版值得搭一套。  
  
仓库地址在原帖里👇

![Tencent AI](https://pbs.twimg.com/profile_images/2003780428591960064/H6DEq1-G_normal.jpg)

Tencent AI@TencentAI\_News

We open-sourced LoopForge：a self-hosted self-evolving cloud platform for AI software delivery.   
  
One "fix this bug" run is luck. LoopForge turns your team's delivery method into SOPs that coding agents can loop-run in the cloud:  
  
→ Roles, not vibes. Plan / code / review / test are separate agents. The writer isn’t the reviewer.  
  
→ Script gates + human sign-off. Builds and tests decide by exit code, not an agent’s word. Nothing ships without approval.  
  
→ Engineering-grade RSI. Each run is scored 0–100; the replay surfaces what broke and writes improvement prescriptions back into SOPs, roles and gates — you review, then apply.  
  
→ Bring your own agents. 10 swappable CLIs (CodeBuddy, Codex, Claude Code, Cursor…). MIT, self-hosted, your keys and code stay on your infra.  
  
Code was never the bottleneck. The handoff is — and LoopForge catches the baton.  
  
🔗[github.com/Tencent/LoopFo…](http://github.com/Tencent/LoopForge)F

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2122300491967373312/vid/avc1/1280x720/EkKRO521GKwc_vXV.mp4?tag=29)

[🔗 View on Twitter](https://x.com/TencentAI_News/status/2122300566869365035/video/1)

[🔗 View Quoted Tweet](https://x.com/TencentAI_News/status/2122300566869365035)

💬2🔄0❤️1👀349📊2
