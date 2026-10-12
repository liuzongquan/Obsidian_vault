---
title: "有人把 Switch 版暗黑2重制版搬上了 iPhone，开源免费，游戏得你自己出\n\nGitHub 上一个叫 D2R Mobile 的开源项目，能把你自己买的 Switch 版《暗黑破坏神 II：狱火..."
source: "宝玉(@dotey)"
category: "技术工程"
score: 70
published: "2026-10-13T01:08:32+08:00"
link: "https://x.com/dotey/status/2109692709627625673"
tags: ["D2R Mobile", "暗黑2重制版", "iOS移植"]
---

# 有人把 Switch 版暗黑2重制版搬上了 iPhone，开源免费，游戏得你自己出

GitHub 上一个叫 D2R Mobile 的开源项目，能把你自己买的 Switch 版《暗黑破坏神 II：狱火...

开源项目D2R Mobile可将用户自购的Switch版暗黑2重制版原生运行在iPhone/iPad上，并附加终局内容。

[阅读原文](https://x.com/dotey/status/2109692709627625673)

## 内容

有人把 Switch 版暗黑2重制版搬上了 iPhone，开源免费，游戏得你自己出  
  
GitHub 上一个叫 D2R Mobile 的开源项目，能把你自己买的 Switch 版《暗黑破坏神 II：狱火重生》（暗黑2重制版）连同“术士君临”资料片装到 iPhone 和 iPad 上离线玩。项目用 MIT 许可证开源，代码免费，仓库里不含任何游戏内容。暗黑2重制版官方只有电脑和游戏主机版本，“术士君临”是今年初推出的资料片，新增了术士职业。  
  
【它怎么做到的】  
  
iPhone 和 Switch 用的是同一类 ARM 处理器，能执行同一套机器指令。所以这个项目没走模拟器的路子，Switch 版游戏的原程序直接在手机处理器上运行，只改写了极少数在苹果系统下不能原样执行的指令（涉及线程寄存器、系统调用和计时器），作者说其余部分逐字节保持原样。  
  
游戏需要的系统服务，由一个专为苹果平台写的小程序提供。画面部分在苹果的图形接口 Metal 上重新实现，着色器（负责画面渲染的小程序）从游戏原版提前翻译好。模拟器要在游戏和硬件之间加一层实时翻译，这里没有这一层。因为跑的就是原版程序，职业、符文之语、掉落规则、任务流程都和原版一样。  
  
【想玩要准备什么】  
  
设备是 iOS 26 及以上的 iPhone 或 iPad，两者共用一个安装包。  
  
游戏要正版 Switch 版本体加“术士君临”资料片，并更新到 3.3.94012 版本。作者说没有资料片的版本不支持，也没测过。  
  
游戏文件要从你自己的主机里取出来，要哪些、怎么取、放在哪，项目单独写了一篇文档。这一步对普通玩家有门槛。  
  
还需要一个 Apple 账号给 App 签名。付费开发者账号功能最全；免费 Apple ID 也能用，但没有 iCloud 存档同步，每 7 天要重新签名安装一次。  
  
仓库里没有游戏程序、美术、文字和数据表，这些都在你自己的电脑上用你自己的文件现做出来。项目声明与暴雪、任天堂没有关联，也没有得到它们的认可，只能配合自己拥有的正版游戏使用。游戏完全离线，不支持联机，不需要登录任何账号。  
  
【怎么装】  
  
有 Apple 芯片的 Mac 并装了 Xcode，是作者主推的路线：把游戏文件放进指定目录，运行准备脚本（检查工具、改写程序、翻译着色器），填好签名信息，构建出 App 装到手机上。准备脚本第一次跑耗时较长。  
  
没有 Mac，可以从项目发布页下载一个不含游戏内容的“空壳”安装包，在 Windows 上用项目的工具把自己的游戏内容做进去，再用 Sideloadly、AltStore 这类自签工具签名装机。这条路的手机第一次启动要花约 7 分钟编译着色器，只有这一次。作者说 Windows 上从做包到真机游玩已经走通，用自签工具签名这一步还在等用户反馈，Linux 上做包也没验证过。  
  
装好第一次打开，App 会让你选“游戏资源文件夹”。安装包本身一百多 MB，游戏资源约 5.6GB 另放进手机，以后升级 App 不动存档和资源。  
  
【玩起来怎么样】  
  
下面的数字都来自作者在项目页上的自述，目前没有第三方测试。  
  
作者说，内测用了 44 台 iPhone 和 iPad，全部完成了普通、噩梦、地狱三个难度的多角色通关。最低实测机型是 iPhone 14 Pro Max（A16 芯片，6GB 内存），能跑满 60 帧。  
  
在 iPhone 17 Pro Max 上，作者测得局内稳定 60 帧，从主菜单进游戏约 1 秒。60 帧时整机功耗约 3.8 瓦，按电池容量换算能连续玩近 5 小时；省电模式降到 30 帧，功耗约 1.85 瓦，续航约翻倍。功耗是在第一幕营地站着、亮度 50% 时测的，续航是换算出来的，并非实际从满电玩到没电。  
  
操作按触屏重新设计：摇杆移动，点地面或 NPC 自动寻路，技能按钮按住连放、拖动可朝任意方向瞄准，双击装备直接穿脱，长按背包空格自动整理。接上手柄会切换到原版的手柄界面，键位和 Switch 一致。整个游戏可以在中文和英文之间切换。  
  
【原版没有的东西】  
  
项目在原版之上加了一套终局内容：通关地狱后开放的 100 层“秘境”，12 关的首领连战，以及建角色时可选的“极乐世界”模式，暗金、套装、符文掉率大幅提高。  
  
便利功能有自动喝药（佣兵也会自动喂药）、低级符文和宝石自动拾取、高价值掉落时手机震动提醒、免费鉴定和回城，仓库也扩大了。多数功能可以在游戏设置里逐项开关。  
  
目前只支持 iPhone 和 iPad。作者说安卓手机用的是同一类处理器，这套做法可以照搬，要换的只是系统服务和图形对接那一层，但作者手边没有安卓手机，希望有人接手。  
  
项目地址：[github.com/jhaizhou-ops/d…](https://github.com/jhaizhou-ops/d2r-mobile)

![Tweet Image](https://pbs.twimg.com/media/HUciQ48XYAAsOAp.jpg)![Tweet Image](https://pbs.twimg.com/media/HUciTptWMAAM1do.jpg)![Tweet Image](https://pbs.twimg.com/media/HUciVQzWoAA-FtG.jpg)

![joe jiang](https://pbs.twimg.com/profile_images/2105461272498274304/cuNj5z1P_normal.jpg)

joe jiang@happyjoejiang

[github.com/jhaizhou-ops/d…](https://github.com/jhaizhou-ops/d2r-mobile)  
  
D2R Mobile 开源了。  
  
把你自己的《暗黑破坏神 II：狱火重生》术士君临带到 iPhone 和 iPad：原版程序原生执行，不是模拟器。稳定 60 帧，约 1 秒进局，触屏操作整套重做，还有秘境等终局玩法。  
  
不含游戏内容，需自备游戏文件。MIT 许可。  
  
[github.com/jhaizhou-ops/d…](https://github.com/jhaizhou-ops/d2r-mobile)

![Tweet Image](https://pbs.twimg.com/media/HUazECwbEAAV3VG.jpg)![Tweet Image](https://pbs.twimg.com/media/HUazECwbIAA-Dt8.jpg)![Tweet Image](https://pbs.twimg.com/media/HUazED3aEAAWVmd.jpg)![Tweet Image](https://pbs.twimg.com/media/HUazEC0boAA0IH_.jpg)

[🔗 View Quoted Tweet](https://x.com/happyjoejiang/status/2109570370877739020)

💬3🔄0❤️6👀2101📊3
