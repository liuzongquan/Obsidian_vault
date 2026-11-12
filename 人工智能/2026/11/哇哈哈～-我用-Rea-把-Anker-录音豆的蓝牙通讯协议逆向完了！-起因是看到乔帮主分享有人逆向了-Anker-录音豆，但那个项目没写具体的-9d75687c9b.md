---
title: "哇哈哈～ 我用 Rea 把 Anker 录音豆的蓝牙通讯协议逆向完了！\n\n起因是看到乔帮主分享有人逆向了 Anker 录音豆，但那个项目没写具体的开源协议条款，公开用可能有问题。\n\n于是乎自己动手，顺..."
source: "Berryxia.AI(@berryxia)"
category: "人工智能"
score: 62
published: "2026-11-12T13:32:36+08:00"
link: "https://x.com/berryxia/status/2120751596762276226"
tags: ["Anker录音豆", "MCP", "千问ASR"]
---

# 哇哈哈～ 我用 Rea 把 Anker 录音豆的蓝牙通讯协议逆向完了！

起因是看到乔帮主分享有人逆向了 Anker 录音豆，但那个项目没写具体的开源协议条款，公开用可能有问题。

于是乎自己动手，顺...

开发者逆向Anker录音豆蓝牙协议并做出录音知识库软件，接入千问ASR与MCP，计划开源。

[阅读原文](https://x.com/berryxia/status/2120751596762276226)

## 内容

哇哈哈～ 我用 Rea 把 Anker 录音豆的蓝牙通讯协议逆向完了！  
  
起因是看到乔帮主分享有人逆向了 Anker 录音豆，但那个项目没写具体的开源协议条款，公开用可能有问题。  
  
于是乎自己动手，顺手给它做了一个软件。目前已经能用的：  
  
① 录音界面：直接用麦克风录，能看录音笔记的条数和分类，也能导入本地录音文件  
② 知识库：所有录音进知识库，可以提问，可以翻看  
③ 角色：每条录音自动识别场景，自媒体、销售、会议沟通、老板这些都有  
④ 看板：最近的录音一眼看完  
⑤ 转录自由：接了千问的 ASR 模型在本地转，也可以填在线的 API Key  
  
最关键的是第 ⑥ 个：我给它做了 MCP，打通了 Claude Code 和 Codex及Grok bot、微信ClawBot等  
  
写文案、记笔记要用到某段录音的时候，不用打开软件，也不用掏录音豆去翻。在对话框里直接问「上周聊某某主题的那段」，它就把内容调出来了。  
  
UI 和细节我再调一下，测试没问题就开源分享给大家，等我几天～

![Tweet Image](https://pbs.twimg.com/media/HW5qkXOaQAA-2uY.jpg)

![Typeless](https://pbs.twimg.com/profile_images/1950384707650154496/fDDpSvrC_normal.jpg)

Typeless@typelessdotcom

🤝 Typeless × Anker [@soundcoreaudio](https://x.com/soundcoreaudio)   
  
🎙️ We're teaming up to make voice working a natural part of your day.   
  
soundcore Work clip-on wearable picks up your voice even in a whisper. Typeless turns the messy speech into clear writing.   
  
📌 Let soundcore Work. You stay Typeless. #Ankerk#Typelesse#LetsoundcoreWorko#YoustayTypelesses#MessyToCleare#AINoteTakerk#VibeCodingi#VoiceDictationi#VoiceWorkinging

![Tweet Image](https://pbs.twimg.com/media/HW0V6OqaoAALaOW.jpg)![Tweet Image](https://pbs.twimg.com/media/HW0WWIAbMAAmJLZ.jpg)![Tweet Image](https://pbs.twimg.com/media/HW0WX9KbYAAHute.jpg)

[🔗 View Quoted Tweet](https://x.com/typelessdotcom/status/2120532006299676699)

💬1🔄1❤️5👀689📊2
