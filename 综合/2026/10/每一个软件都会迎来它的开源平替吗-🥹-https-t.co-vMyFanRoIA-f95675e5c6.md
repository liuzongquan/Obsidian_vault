---
title: "每一个软件都会迎来它的开源平替吗 🥹\n\nhttps://t.co/vMyFanRoIA"
source: "Geek(@geekbb)"
category: "综合"
score: 68
published: "2026-10-14T12:52:05+08:00"
link: "https://x.com/geekbb/status/2110232151509856713"
tags: ["PhotoCraft", "Rust开源", "MCP"]
---

# 每一个软件都会迎来它的开源平替吗 🥹

https://t.co/vMyFanRoIA

开发者用纯Rust重实现Photoshop类修图工具PhotoCraft，支持本地合成与MCP/CLI结构化命令驱动。

[阅读原文](https://x.com/geekbb/status/2110232151509856713)

## 内容

每一个软件都会迎来它的开源平替吗 🥹  
[github.com/storytold/phot…](https://github.com/storytold/photocraft)A

![Tweet Image](https://pbs.twimg.com/media/HUkMyHaaEAAxaf-.jpg)

![MindfulReturn 身心修复局](https://pbs.twimg.com/profile_images/1976288711743774720/aQHjghWV_normal.jpg)

MindfulReturn 身心修复局@MindfulReturn

开源修图神器 PhotoCraft：本地 AI 控图层，省掉一堆云端 token  
  
storytold 用纯 Rust 从零写的 Photoshop 净室重实现：图层 / 蒙版 / 调整层 / 图层样式 / 矢量 / 笔刷，还能真开真存 PSD。原生 GPU（wgpu），无 Electron，离线可用。  
  
优点很实在：  
1. 手感对位：快捷键、面板、工具路径跟 PS 接近，老用户上手成本低  
2. 工程硬：307/309 测试 PSD 往返渲染对齐；CPU/GPU 双合成器互验  
3. Agent-ready：500+ 命令同一套注册表——UI、CLI、JSON 控制通道、MCP 都能驱动同一引擎  
  
能不能用 AI 控修图、还省 token？能。关键不是「再烧一轮生成式改图」，而是让 Agent 发结构化命令在本地跑：photocraft-cli run 批处理、调 Curves/锐化；photocraft-cli mcp 挂 MCP；桌面端 --control 环回控 UI。像素合成在本机完成，不把整图反复塞进云端多模态——比「对话式修一张图烧一堆 vision/gen token」便宜得多。  
  
注意：仍是 early alpha，AI/生成式功能、部分专业深度还没齐，别当生产级 PS 替身。  
  
[github.com/storytold/phot…](https://github.com/storytold/photocraft)[getartcraft.com/apps/photocraft](https://getartcraft.com/apps/photocraft)#PhotoCraft#开源#Rust#Agent#MCP#修图

[🔗 View Quoted Tweet](https://x.com/MindfulReturn/status/2110185891109224588)

💬1🔄0❤️1👀577📊1
