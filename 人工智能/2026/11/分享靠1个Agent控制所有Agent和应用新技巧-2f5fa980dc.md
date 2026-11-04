---
title: "分享靠1个Agent控制所有Agent和应用新技巧"
source: "卡尔的AI沃茨"
category: "人工智能"
score: 70
published: "2026-11-04T09:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247512827&idx=1&sn=565247d44f57bdd052d99150ee125b3c"
tags: ["agent-desktop", "Grok Bot", "电脑操作"]
---

# 分享靠1个Agent控制所有Agent和应用新技巧

作者分享用Grok Bot配合agent-desktop操控其他Agent与应用的操作技巧。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247512827&idx=1&sn=565247d44f57bdd052d99150ee125b3c)

## 内容

卡尔的AI沃茨 2026-11-04 09:46 浙江

两周前我吐槽Grok Bot控制终端codex绕开沙箱用上gpt独一档的computer use能力失败率奇怪的难题终于被我解决了，不只是浏览器自动化，是能操控本机里其他Agent，能操作剪映做AI剪辑，在第二次操作的过程中还可以完全不消耗额度，非常Amazing。

先说一下结论，目前最佳搭配是，

Grok Bot➕vercel开源的agent-desktop

因为openai没有开口子所以现在想要用codex同款computer use有两条技术路线。

1️⃣ amontlabs的LCU（Local Computer Use）跟codex用的同一条路，通过macOS的accessibility API读取界面，用accessibility动作去点击输入拖放。

好处是能「看懂」界面，知道哪个是按钮、哪个是输入框。坏处是，如果app的UI不暴露给 accessibility tree，就抓瞎了。它们都需要一个模型在后面做视觉理解和决策，所以截图，识别，规划动作都烧tokens。LCU作为MCP工具我在grok bot调用的时候也是走Codex的token。

2️⃣agent-desktop走的是另一条路CGEvent 注入。它不通过 accessibility API，是直接在操作系统层面模拟鼠标和键盘事件。按下，移动，释放，跟我手指在触控板上划一样。app 收到的就是真实的输入事件。它本身只是一个 CLI工具，不做任何推理，所以单独跑agent-desktop的命令是零额度消耗。

但agent-desktop不会自己思考。要告诉它点哪里，拖到哪里，等多久。这个「告诉它」的工作可以交给1个agent来做，写成脚本后回放时，消耗的额度是零。

重复的操作步骤遇到可变项，比方说ai剪辑就是素材不同导出分辨率不同，才需要模型介入，这样换来就是操作速度会快很多。同样是剪辑视频，第一次用了13分钟但是第二次用37秒就搞定了，LCU平均是4到5分钟。

但也不是完全没有缺点。agent-desktop模仿是真实输入所以需要占窗口，不像LCU可以在后台慢慢跑，最佳搭配还是mac mini。

还有一个技术点区分来这两套方案，

1️⃣ 我仔细对比了ai剪辑每步的操作时间，LCU在素材拖拽里浪费大部分时间，后面发现剪映是Electron套壳的自绘 UI，时间线区域的drop target对accessibility API几乎不可见，用人话说就是发的拖拽指令剪映根本收不到

2️⃣agent-desktop就没这麻烦，duration给了800ms的慢速拖动。对剪映来说这就是一个真实鼠标操作，跟人手拖一样。

果然这种在不断尝试慢慢找到正解，

在啥都可以问agent的现在还是很爽的，

现在我们都可以用1个Agent控制各种应用了！

这把效率又原地起飞了！

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e33675b9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTk3NzYzNw%3D%3D%26mid%3D2247512827%26idx%3D1%26sn%3D565247d44f57bdd052d99150ee125b3c)
