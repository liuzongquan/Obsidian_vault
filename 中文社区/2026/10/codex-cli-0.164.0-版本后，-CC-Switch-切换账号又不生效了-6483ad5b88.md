---
title: "codex cli 0.164.0 版本后， CC Switch 切换账号又不生效了"
source: "V2EX · OpenAI"
category: "中文社区"
score: 65
published: "2026-10-24T11:51:31+08:00"
link: "https://www.v2ex.com/t/1251444#reply1"
tags: ["codex cli", "0.164.0", "账号切换"]
---

# codex cli 0.164.0 版本后， CC Switch 切换账号又不生效了

用户发现 codex cli 0.164.0 移除 tui_app_server 开关导致 CC Switch 切换账号失效，可用 --no-daemon 规避。

[阅读原文](https://www.v2ex.com/t/1251444#reply1)

## 内容

更新到 codex cli 0.164.0 版本后, 运行的

```
codex --disable tui_app_server
```

也没有办法 CC Switch 切换账号生效了。

## 解决方法

确认 0.164.0 已移除 tui\_app\_server 开关，旧参数无法再关闭它。CC Switch 写入账号文件；--no-daemon 会绕过可能保留旧登录状态的共享后台服务。

```
codex --sandbox danger-full-access --no-daemon
```

这样写就解决了
