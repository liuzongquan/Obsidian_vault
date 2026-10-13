---
title: "最近 Codex 的一个 bug 请大家注意一下，https://t.co/5qLtwqm0jy\n一下冲到了 HN 的头条，新版 Codex CLI 默认把自己从用完就退变成了常驻后台的服务。\n\n第一..."
source: "Viking(@vikingmute)"
category: "综合"
score: 70
published: "2026-10-13T21:49:12+08:00"
link: "https://x.com/vikingmute/status/2110004934066503865"
tags: ["Codex CLI", "daemon bug", "常驻进程"]
---

# 最近 Codex 的一个 bug 请大家注意一下，https://t.co/5qLtwqm0jy
一下冲到了 HN 的头条，新版 Codex CLI 默认把自己从用完就退变成了常驻后台的服务。

第一...

用户指出新版Codex CLI默认启动后台守护进程，自动更新会打断任务，附临时禁用方法。

[阅读原文](https://x.com/vikingmute/status/2110004934066503865)

## 内容

最近 Codex 的一个 bug 请大家注意一下，[github.com/openai/codex/i…](https://github.com/openai/codex/issues/48195)  
一下冲到了 HN 的头条，新版 Codex CLI 默认把自己从用完就退变成了常驻后台的服务。  
  
第一次敲 codex，它会顺手起一个后台守护进程。之后你敲的 codex 只是个客户端，真正干活的是 daemon。所以窗口全关了，进程还活着。  
  
daemon 不跑你用 npm 装的那份，而是把一整套包复制到 ~/.codex 下自己跑。你升级或降级 CLI，它还是老样子。  
  
自动更新会打断任务，它每小时自己检查更新，更新完重启 daemon，长任务会被打断，环境变量被锁死，还会串不同任务，太搞笑了。  
  
这玩意儿都有点像 malware 了，我查了一下我本机 确实有残留，太草台了，而且现在还没解决。  
  
临时解决可以用：codex features disable daemon\_auto\_start 启动的时候不自动启动 daemon

💬1🔄0❤️0👀846📊2
