---
title: "周一我分享了自己折腾了一年的Agent自动化系统，发之前其实战战兢兢的，怕大家觉得这就是个玩具，没想到反响这么好，这么多小伙伴说很有用。\n\n所以，我也花了两天世界，重新打磨了一下，借鉴了Pi极简内核与..."
source: "数字生命卡兹克(@Khazix0918)"
category: "综合"
score: 70
published: "2026-11-04T14:07:10+08:00"
link: "https://x.com/Khazix0918/status/2117861191305609408"
tags: ["Agent-Autoloop", "插件架构", "开源"]
---

# 周一我分享了自己折腾了一年的Agent自动化系统，发之前其实战战兢兢的，怕大家觉得这就是个玩具，没想到反响这么好，这么多小伙伴说很有用。

所以，我也花了两天世界，重新打磨了一下，借鉴了Pi极简内核与...

开发者开源其打磨一年的Agent自动化系统Agent-Autoloop，借鉴极简内核与一切皆插件架构。

[阅读原文](https://x.com/Khazix0918/status/2117861191305609408)

## 内容

周一我分享了自己折腾了一年的Agent自动化系统，发之前其实战战兢兢的，怕大家觉得这就是个玩具，没想到反响这么好，这么多小伙伴说很有用。  
  
所以，我也花了两天世界，重新打磨了一下，借鉴了Pi极简内核与Extensions的设计，以及DeepSeek Harness「一切皆插件」的架构理念，对我的这套 Agent自动化系统进行了大幅的抽象和解耦。重新设计了最核心的内核中台，其他的无论事件、通道、Agent执行等等，全部抽离成了插件，甚至后续的CI体系，大家也可以做成自己的插件，这样，方便兼容更多人，有更好的魔改的可玩性，也能更方便的热插拔。  
  
然后也觉得，直接开源了：[github.com/KKKKhazix/agen…](https://github.com/KKKKhazix/agent-autoloop)   
  
名字很直白，叫Agent-Autoloop，初期肯定还有很多的小BUG，欢迎大家来提Issue、提PR，随便魔改。万一它真的能帮到一些人，那就太开心了！

![Tweet Image](https://pbs.twimg.com/media/HWQngceaoAAH7gq.jpg)

![数字生命卡兹克](https://pbs.twimg.com/profile_images/1756592360367259648/GXJ4Kl6w_normal.jpg)

数字生命卡兹克@Khazix0918

[x.com/i/article/2117…](https://x.com/i/article/2117715340914499584)

[🔗 View Quoted Tweet](https://x.com/Khazix0918/status/2117776745688646139)

💬13🔄7❤️41👀3002📊17
