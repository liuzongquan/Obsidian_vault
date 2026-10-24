---
title: "battledrones v14: Compass Rose, a four player map"
source: "Simon Willison's Weblog"
category: "综合"
score: 60
published: "2026-10-24T11:59:57+08:00"
link: "https://simonwillison.net/2026/Oct/24/battledrones/"
tags: ["battledrones", "Claude Opus 4.5", "四人地图"]
---

# battledrones v14: Compass Rose, a four player map

Simon Willison 发布 battledrones v14，其中新增的四人地图「Compass Rose」由 Claude Opus 4.5 根据提示词生成并调整 Websocket 联机代码。

[阅读原文](https://simonwillison.net/2026/Oct/24/battledrones/)

## 内容

**Release:** [battledrones v14: Compass Rose, a four player map](https://github.com/simonw/battledrones/releases/tag/v14)

I added four player online mode to [Battledrones](https://simonwillison.net/2026/Oct/20/battledrones/) - previous maps were limited to two.

Here's the initial prompt I used:

> `Add a new map for a four player battle - four way rotational symmetry, up to four AI players, works with the WebSocket non-audio based multiplayer mode so up to four human players can join (any spare slots use AI)`

Claude Opus 4.5 added a new map called "Compass Rose" and modified the WebSockets multiplayer network code to support up to four players for that map, joining via share links or QR codes.

![The new map does indeed look a bit like a rose - it uses the cold and ice biome. Also shown are purple robots battling on the map.](https://raw.githubusercontent.com/simonw/battledrones/v14/progress-shots/v14/compass-rose.jpg)

The new teams use robots themed in purple and green, joining the existing blue and red designs. You can preview those colors in [the updated model browser](https://simonw.github.io/battledrones/models.html).

Tags: [game-design](https://simonwillison.net/tags/game-design), [projects](https://simonwillison.net/tags/projects), [claude](https://simonwillison.net/tags/claude)
