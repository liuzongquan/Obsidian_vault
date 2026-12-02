---
title: "破案了！神秘模型是Step 5，但这次进步这么大？！（附实测）"
source: "袋鼠帝AI客栈"
category: "人工智能"
score: 78
published: "2026-12-02T18:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247523224&idx=1&sn=97fedd849df04631dbab7d2cdda8f3cc"
tags: ["Step 5", "阶跃星辰", "AA评测40分"]
---

# 破案了！神秘模型是Step 5，但这次进步这么大？！（附实测）

博主实测确认匿名模型为阶跃Step 5正式版，AA智能指数40分，Token消耗与API成本显著下降。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkwMzE4NjU5NA==&mid=2247523224&idx=1&sn=97fedd849df04631dbab7d2cdda8f3cc)

## 内容

原创 袋鼠帝 2026-12-02 18:55 云南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ceaf393&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PSUm0m4kgNcv2mBbF688xfUYq21GjZ7EmLtAgTfQJuuDeCh3oPdPnAoyspviaicfEV9f7UF03qFG6ibYFmEI5uu92e2ILNsLbr4Rw%2F0%3Fwx_fmt%3Djpeg)

才一周就判若两“模”，Step 5让我有点刮目相看。

大家好，我是袋鼠帝

昨天早上看到阶跃星辰发了一篇公众号：

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=095dac2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PS4XyiarDiatibW2Mw9cQBhn9TI0XodnNexxyUeSuJd6CaJjr9cVyma7Nr1m3gPBibyehQF8ZmmW1pJoxCrNvBecnJPIG6dQJ0yP2E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

破案了，原来上周我分享的匿名模型就是阶跃的Step 5的早期版本...

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=ee8efb84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PRL1k3D9y97iaLGEtBAaCgJ08IULe4R0vv2OIFMfLwf5FhJwlJialawdkBhVDCpRlknysIVoFziaLaXQhjUe4bMzobKMCB422YKFA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当时大家在评论区猜 Qwen 的最多，也有押 GLM、DeepSeek 和阶跃的，押阶跃的兄弟这次真押中了🤣（可惜是无奖竞猜😄）

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e500a47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSIMvwzJR7gh4adDiccUMaFXy45YxABL3kbp6icqwRdYURBiapwvJ2VwDSjbkuBicbLFUQwcGic4p9p20wCdYR0rRdVsRoEj7ZeldRk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

看了一下这次Step 5的跑分啥的，都还不错哎

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2c0eda3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PRUSpVpeqZ8ic3fu1t0rArWJkKysGxjK0qJVTQCDVmPB9wDGS6a84xPQ5ZE4vtjMFSFzW870RhsfJQ2MvCZeFmyiabia14TgBocCs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

即便在在全球权威的 Artificial Analysis 评测中，Step 5 综合智能指数（Intelligence Index）都能达到 **40 分**，相比 Step 5 Preview 的 29 分进步已经非常大了**。**

而且这次正式版中，整套 AA 评测输出 Token 总量比 之前的Preview 少了约 38%，单任务加权平均输出 Token 少了 53%，算下来单任务 API 成本降了 36%，这就是加量还减价吗。

然后它在Coding、Working、审美（设计）、科研方面都有不错的提升～

说真的，这次Step 5 还给了我不小的惊喜，因为我之前用HungerG的时候，我感觉它是真滴偏科，只能在某些特定场景能表现的还不错。

但这次Step 5全面发展，各个方面都还挺不错的。

好了，话不多说，是骡子是马拉出来溜溜，我跑了5个案例。

*PS：把Step 5的API接入了Qoder*

**1、瓶中的海洋世界（看看综合审美）**

先看成果：

看到它的第一时间是不是觉得还挺漂亮的，水面，灯塔和航船的融合还不错。

虽然比不上GPT-6.2 Astra的精细，但官方说它的审美能力提升了，确实是的真提升了。

我交给它的只有两张图，一张模糊的参考图和一张概念图。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd91a42b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQTzr9icX6cRhec83B5iafibwdIJuroGn0D4ya2VibGKz78NG86dNbrlKc4HqehL35V4ctkphV2Fg1YZshAa3npicLkNO1mV59eozQ4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=e75cd6c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRezTX7Q3RicyahcVdZs2bTALpCAIKMEvjfYnsPIpzaicTCsSIzD4gico0P4bJjNsqTiagO4RCXWVLSpV30hib88A4zuoysCU25PDGk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当它看完后给出了详细的思考和建模方式

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa73ea3e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PRlibP5Fudm48KEkX5HGiasQfak0ZyRtcXIsSNS9d7EjNEBhB8PA2oSD7zaStib1zRnQP8PN1XjloA6Hyx790SyQ5PdG3J9qf0uMA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**2、模拟卡包开卡效果（看下细节动画动态实现能力）**

看看成果：

可以看到撕口处出现的彩虹光芒，各种光效，爆包时候的特效，包括卡片放大的浮雕，都比较完美的复现了出来。这个做的是真不错，而且是一次直出的。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=72300a1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSVrmzB01a3xLS4CLVFboibvrV8gjam8q9lBOg8CHPcrqXA2Ce1QCLxfXiacC010CuMPusD4TIDia7kFt0seBzmqY2NSwTALVviaia0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c91fab1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PQqqAvIicDa7a9dlUIje4fKav9FkbJ9TUNYanXNicQoAjayUQg1vibnjx5ybNibw0sSfPFiaQQW5JnEdRiaocCzwdntFPlFEkFLLFa9c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fb30ac9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PTFvnsFibDPyTeatRb6ScwWibiapN8h5kABFqOKjKp3Z14GQ4BibFQfrrkAhlTCPmWAY6aia82JGpYmbTgiayO5ubdnhXIh52XvZ8mOI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PROMPT

卡包开卡效果

7 行 · 上下滑动 ↕

用 Three.js 做一个单文件 index.html 的「3D 卡包开箱」网页，

复刻下面描述的完整流程。所有资源程序化生成或用占位贴图，不依赖任何外部图片；可用 CDN importmap 引入

three、three/addons（EffectComposer / RenderPass / UnrealBloomPass / RoundedBoxGeometry / RoomEnvironment）。

全流程必须 60fps，窗口自适应。

一、整体舞台（Stage）

1. 场景：PerspectiveCamera fov 35，位置 (0, 0.4, 9)，看向 (0, 0, 0)。PMREMGenerator + RoomEnvironment 做环境反射。

2. 两套灯光主题，右上角按钮一键切换（带 0.6s 渐变过渡）：

- 暗房聚光：背景 #0b1210 近黑墨绿；顶部 SpotLight 做锥形舞台光打在卡包上；地面 plane 用 MeshStandardMaterial

  metalness 0.9 roughness 0.2 做镜面反射；加微弱青绿色雾气（FogExp2 密度 0.04）。

- 白昼展台：背景 #f3f2ee 米白；换成 HemisphereLight + DirectionalLight；地面 roughness 0.6。

3. 背景「竖向金属帘」：用 80～120 根细长的 PlaneGeometry 竖条随机排布在 z=-3～-6，材质金属度 1、

颜色随主题切换（暗房：#1a2a26，白昼：淡彩虹色相偏移），每根用 sin(time + i) 做轻微亮度闪烁和 0.02 的左右摆动。

4. 环境粒子：200 个四角星小 Sprite 在空中缓慢漂浮闪烁（Canvas 画四角星贴图），主题切换时颜色同步。

5. 后期：EffectComposer + UnrealBloomPass(strength 0.9, radius 0.6, threshold 0.35)，暗房下 bloom 更强、白昼下 0.4。

6. 自定义光标：隐藏系统光标，用一个 DOM 圆环（半透明白、1px 描边、20px）跟随鼠标，按下时缩到 0.6 倍。

二、卡包模型（Pack）

1. 外形：2.4 × 3.4 × 0.25 的圆角扁盒（RoundedBoxGeometry radius 0.08），上下边各有一排锯齿封口

（用 24 个小三角组成的 ExtrudeGeometry 拼在顶部和底部，锯齿高 0.18）。

2. 正面贴图：用 Canvas 2D 程序化绘制 1024×1440 贴图，内容从上到下：

- 顶部小字「★ TEAR SEAL ★」；标题「PRISM」大字白色无衬线，右侧一个金色圆角胶囊标签「GOD PACK · OMNI」；

- 中央一个带可爱表情的四角星吉祥物（白→粉→蓝渐变，两个黑豆眼 + 微笑嘴，带高光）；

- 底部「SERIES 01 // ARCHIVE」「5 FOIL CARDS」「METALLIZED EDITION · HOLO GUARANTEED」三行小字；

- 整体底色为深紫→蓝紫渐变。

3. 侧边与背面：深紫金属色，背面用 Canvas 写「PRISM · SERIES 01」。

4. 全息镭射材质：在 MeshPhysicalMaterial（metalness 0.7, roughness 0.25, clearcoat 1, clearcoatRoughness 0.1）

上叠一层自定义 ShaderMaterial 做 iridescent：根据世界法线 + 视线方向算 fresnel，用 hue = fract(fresnel\*2 + dot(normal, viewDir) + time\*0.1)

映射到 HSL 彩虹，additive 混合，强度 0.35，让卡包表面像镭射袋随视角变色。

5. 待机动画：y 方向 sin 浮动 ±0.08、rotation.z = sin(t\*0.5)\*0.05、rotation.y 随鼠标位置 ±0.25 做视差跟随；

顶部随机冒出 3～5 个小星星粒子向上飘散。

6. 表情系统：吉祥物表情用两张 Canvas 贴图切换——「微笑」（默认）和「>\_< 冒汗」（被拖拽时），

切换时加 0.15s 的 squash & stretch（scale.y 0.85 再回弹）。

三、特效一：360° 鎏金扫光（Light Sweep）

进入页面 1s 后自动播放一次，点击卡包也可重放：

1. 一个金色圆环（RingGeometry 或用 Shader 画的细线环）从卡包中心 scale 0 → 6 扩散，opacity 1 → 0，时长 1.2s。

2. 同时一道金色高光沿卡包表面水平扫过：在 iridescent shader 里传入 sweepX（-1 → 1 随时间变化），

abs(uv.x - sweepX) < 0.08 的区域加 2 倍金色高光。

3. 卡包整体 emissive 短暂提亮（金色 #f5c76a），边缘 bloom 泛光。

四、特效二：物理弹性撕包（Tear）

1. 撕口：卡包左上角有一个圆形「撕口」标记（半径 0.18，金色圆点）。鼠标按下撕口后进入拖拽状态。

2. 撕条 = 96 段弹簧链：沿卡包顶部一条水平线放 96 个质点，每段用 verlet 积分 + 距离约束（弹簧刚度随拉伸

超过阈值而变硬），光标位置是第 0 个质点的锚点，拖动时整条链像鞭子一样被甩动。

撕裂进度 = 已被拉开超过阈值的质点数 / 96；链未撕开的部分保持原位。

3. 拖拽时：卡包本体跟着被拉伸方向倾斜（rotation 朝光标方向偏 ±0.35，用弹簧回弹），表情切到「>\_< 冒汗」，

光标处出现细小白色裂纹粒子。

4. 彩虹光柱：从撕裂点喷出 5 条并排的 TubeGeometry，颜色固定为 #ff6b8a / #ffb347 / #ffe66d / #6ee7b7 / #60a5fa，

顶点用 sin(y\*8 - time\*6) 做波浪扭动，沿撕开方向弯曲向上冲出画面外，additive 混合。

5. 撕裂进度到 100% 时触发「爆包」。

五、特效三：爆包（Burst）

1. 顶部锯齿条作为独立 Mesh 脱离卡包，带角速度飞向右上方并旋转消失（1s）。

2. 卡包壳体向下弹开、向右飞出，带 1.5s 的阻尼旋转。

3. 冲击波：两个同心金色圆环从中心扩散（0.8s），伴随 camera shake（幅度 0.08，0.4s 衰减）。

4. 纸屑爆开：一次性生成 300 个粒子，三种形状（矩形纸片 / 四角星 / 圆点），颜色池

#f6c344#ff8fab#7fd3f7#b9a8f5#ffffff，初速度向四周随机 4～9，重力 -6，带角速度旋转，3s 后淡出。

5. 5 张卡从卡包位置以扇形弹射飞出，初速度不同、旋转不同，0.6s 后用弹簧插值落位到扇形排布：

x = (-2.9, -1.45, 0, 1.45, 2.9)，y = (0.1, 0.35, 0.5, 0.35, 0.1)，rotation.z = (0.12, 0.06, 0, -0.06, -0.12)，

形成「中间高两边低」的弧形，z 方向中间靠前。

六、卡片系统（Cards）

1. 卡片几何：1.7 × 2.4 × 0.03 的 RoundedBoxGeometry（radius 0.06），正反两面贴图 + 侧面深色。

2. 卡背贴图（Canvas 1024×1440）：底色 #151a2e 深藏青，细金色双线边框四角做切角，顶部小字「ARCHIVE · S01」，

中央一个四角星 + 三个不同倾角的椭圆轨道线 + 中心发光核心（青→品红渐变球），底部小字「PRISM COLLECTIBLE」。

3. 卡面贴图（Canvas 1024×1440），结构：

- 左上角红色「NEW」胶囊、右上角深色胶囊写类型（如「熔金日冕」）；

- 上半部 70% 为插画窗口（圆角矩形，放吉祥物图 + 各自主题背景）；

- 下半部白色（普通）/奶油色（ULTRA）/彩虹斜纹（SECRET）面板：左上大字英文名，右上小胶囊写英文类别（SOLAR/ORIGIN/RELIC/NEBULA/COSMOS），

  下一行中文「中文名 · 英文副标」，底部左「NO. xxx/012」、右「★★★★ HOLO RARE」。

4. 五张卡的数据（按视频顺序）：

5. 卡片材质：MeshPhysicalMaterial clearcoat 1、clearcoatRoughness 0.05、metalness 0.2，正面上叠 iridescent shader

（同卡包，强度按稀有度：HOLO 0.25 / ULTRA 0.5 / SECRET 0.8，SECRET 额外加「反闪」：hue 随鼠标反向流动）。

6. 霓虹描边：用略大于卡片的 RoundedBox 做 backside 发光壳（MeshBasicMaterial additive），

颜色按稀有度：ULTRA → #ffb347 琥珀橙，SECRET → #ff5ec4 品红，HOLO → #38e8ff 青色；

卡背朝上时描边可见（作为稀有度预告），翻面后描边淡出到 0.3。

七、交互：按住横扫连翻（Reveal）

1. 鼠标按下后在卡片上横向扫过，扫到哪张翻哪张（不需要抬起），每张翻转用 0.5s 的 easeInOutBack 做 rotation.y 0 → π，

翻转过程中卡片 scale 1 → 1.08 → 1 并向前 z +0.4，产生「拿起再看」的手感。

2. 翻到 ULTRA：卡片位置扩散一个琥珀色圆环，顶部横幅弹出「ULTRA RARE HIT / 超稀有金卡 · {英文名}」。

3. 翻到 SECRET：横幅「SECRET RARE DISCOVERED / 秘藏幻彩出货 · {英文名}(逆闪异画)」，同时 camera shake 幅度 0.15，

并从卡片喷出 50 个彩虹星星粒子。

4. 横幅：DOM 实现，圆角胶囊、深色半透明底、金色细描边、上排小字英文 letter-spacing 0.3em、下排中文字体 16px，

从上滑入 + 淡入，停留 2.5s 后淡出。

八、交互：3D 视差检视（Inspect）

1. 点击一张已翻面的卡：该卡用 0.5s 弹簧插值到 (0, 0.2, 3) 放大 1.9 倍居中，其他卡 scale 0.85 且 opacity 0.5。

2. 鼠标移动时卡片做 rotation.y = mouseX\*0.35、rotation.x = -mouseY\*0.25 的倾斜；

卡面内容按层做视差：插画层 z 偏移 +0.06，文字面板 z 偏移 +0.03，霓虹边 z 偏移 -0.03，形成 2.5D 层次。

3. 一道白色高光带随鼠标扫过卡面（holo shine：uv 空间里 abs(dot(uv - 0.5, dir)) < 0.05 加白）。

4. 再次点击或按 ESC 返回原位，状态条文案切到「12 卡丝绒典藏图鉴 · 异画闪构实时收藏」。

九、UI 层（DOM 覆盖在 canvas 上）

1. 顶部中央 Logo「SimpleMkt」（白色无衬线、字重 600、字距 -0.02em）。

2. Logo 下方状态条：深色半透明圆角胶囊，左侧绿色小圆点，右侧 13px 文案，按阶段切换：

- 待机：「装填欧皇全闪包 · 360° 鎏金光带与封口流光」

- 白昼：「白昼/暗房双光效舞台 · 插包透视稀有度光晕」

- 撕包：「物理弹性拉扯 · 96 段控向鞭与彩虹光柱爆发」

- 爆包：「GOD PACK TRIGGERED · 欧皇全闪包降临 · 5 张全高罕悬空卡」

- 翻卡：「星盘卡片背光夜莺 · 按住横扫连翻与秘藏压轴震屏」

- 检视：「分区全息与对旋激光闪膜 · 3D 视差立绘检视」

- 收藏：「12 卡丝绒典藏图鉴 · 异画闪构实时收藏」

3. 右上角胶囊按钮：太阳/灯泡图标 + 「暗房聚光」或「白昼展台」，点击切换主题。

4. 文字切换用 fade + 轻微上移动画。

十、状态机

IDLE → LIGHT\_SWEEP(自动 1.2s) → TEAR\_READY → TEARING(拖拽) → BURST(1.2s) → SPREAD(0.8s) →

REVEAL(连翻) → INSPECT(可选) → COLLECTION。

每个状态有 enter/exit，状态条文案、按钮可用性、光标样式随之切换；BURST 不可逆。

十一、音效（WebAudio 程序化，默认静音，右上角有开关）

撕包用白噪声 + 带通滤波随撕裂进度升调；爆包用低频 boom + 高频 whoosh；翻卡短 chime，

SECRET 稀有度时 chord 上扬。

十二、质量要求

- renderer.setPixelRatio(Math.min(devicePixelRatio, 2))，窗口 resize 自适应，窄屏时相机自动拉远保证 5 张卡完整可见。

- 粒子用 InstancedMesh，贴图全部 Canvas 程序化生成，离线可跑（CDN 仅 three）。

- 代码分模块注释：Stage / Pack / Tear / Burst / Cards / Reveal / Inspect / UI / State。

- 交付后自查清单：① 能切主题 ② 卡包能浮动和视差 ③ 扫光能播 ④ 能拖拽撕包且链会甩 ⑤ 撕完能爆包出纸屑

⑥ 5 张卡扇形落位且边色对应稀有度 ⑦ 按住横扫能连翻 ⑧ 翻稀有卡有横幅和震屏 ⑨ 点卡能 3D 检视 ⑩ ESC 能返回。

但也侧面反映出Step 5的指令遵循不错。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf76998a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PT6JZPYkYC5CwXJ3DBoqnYJa2x4QDgYamgHe3AibedgC9gUicxzx37YMun2HoHCa7tIAB3XNPjntIS4K7PQTXP86qz3NiczuarrUg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**3、详细概念图+实时建模（结合识图+建模精准度）**

成果：

我用GPT-image2.6生成了两张参考图

可以清楚的看到Step 5对整个模型的实现还是不错的，哈尔的城堡有些复杂，Step 5做了简易的版本。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=90998d31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQLDHL0uv2KlWKTicwYlBb8yTEMTsnwB72ab7nicfyRfhDlEeGds2Oa7YGVGrfu4FibsqIe9IBW9cFiaqJVvBVS8ibdXfNAjKTnWGcE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d907f4a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPF8icWqEe2PR7jzVKy70uptHWXNXwV7dLdYjmtXKBic8IYGtGuTgZVuxutDxcL95iceM4ZA7FTFicThjVYTgud4MW1Nc5r62uYiafoA23eIwas64%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

而且，这次也是一轮就跑出来的效果

风车用了21min20s，城堡难一点用了1h13min。说明它长程任务稳定性还是ok的。

而且拒绝雷霆大思考，就有些模型看似深度思考，但是往往会跑偏，思考半天搞出来一坨。

但Step 5不会，它会根据任务难易程度去控制思考、执行时间，难的就会久一点，简单的就更快。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2f4a91f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTPV5OMjUtrd2XPO9JOLD9GlufkS5NtRncrW2Vckc0xOJPNIZ4BsU69AjLAtZqheCX4XribagicxpQnh1IPQwS3UrBOiaJQwibV84A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=68dc0fa2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSFZpG8mYG8BO6yP7Wfduejx8kQWhLZuWwcbYqQp1icFGRMsJXegIVOEVcJp1jLdib5IkAuFVHeozROLSSCkQntibw7BM3z8vQsV4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**4、卡纸化的特效代码生成视频**

继续看成果：

看得出来Step 5对这种特殊艺术形式的识别和使用还是比较精准的，随着视频镜头的移动场景的无色卡纸将会随着镜头小猫涂上色并立起来，呈现出一个美术场景。

这个视频是由下面这个Skill+Step5共同完成的。

<https://github.com/xikhar/papercraft>

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6247509&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQcnX7gEIXPLS4UnQzDftfQyoaYOiabtEnqwgkaYrTibICuZXeUVhD2iapq0z2DHPiccBLtjHXlgNOicdGiaF5GT7iaZf2mhjJyxdDl4Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

papercraft主要提供了这种卡纸化方法的提示词和一些小工具，Step 5理解了整个Skill的操作流程并搞定了。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f441027&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PTymicaseibrXYloXeRa9V2V6icvjmCRan0taOoqRnIQfgib8YoSSibrWwGNiaG22CXv56lWL9IHy0RD7g2hHORaGs5796sTOQVw5TEA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

并且是我短短一句提示词还是一轮对话就做出来了，但这个耗时比较长

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a68aec1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PR1uViakJibedllLrAEZFAicETP2HCtOl03BZRGVGKyuziaKy5kPLkIsVUnIXCOiaFxpPTslFYS2xfiaxaMBubsDXHbHfQzTokS6v6Wg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

用了1小时21分钟

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=5287705a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PSArmjt9PjIoNPib7ydiagrXy8DQpia0DaOYVAR2Vw9aKHoDgEzxEEjNvS3dKj7Q9tu8ibiciaCanicaDMrp9h96u6l2YUEomNW9eiapE0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**5、“黑洞入侵城市”（低成本做小游戏）**

成果：

可以清楚的注意到在用three.js搭建的效果中，不论是建筑，黑洞的动漫效果，都是可用水准

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a797c43&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PScjssYIGZSysGpAc9uW35g5PibMlQ3nxecVicbZHUa1mmyl3cicNvzCwJba9eTh8JjjfoibnziasD8RlSHKywfQ6JcV2RibbpnlOfug%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5c865b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPF8icWqEe2PQmn7qPwu8ZI9Avx0Zn9jN6gTQAFkVG1klkHXqtKOh4gibAREdKGX1KFTTRe59KOO9YT8wklnXOTvRcqCfNwUWkQS5LeicSeSUgU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f1eab00&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSuRY7ib6otTL2EVpWuZNRSQ4gBmJTx4gmkPhOI2AHNcdn4dBGg6zBCpAk8WSG1YiccC6iaKwxiaoSuKBfUAECgpcw0u7zuJ3ys6J8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

形象，特效，房子都做得不错，后面这个"黑洞"越吃越大，这个也没有bug，整个游戏的可玩性挺高的，我直接玩嗨了～

这个项目我也是用了一轮Goal（目标）就做出来了，调用了模型94次，我只能说Step 5这次的进步是真滴大。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8cb18cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSjjo5LpUqwScqqnWfMBoIlyayVccDPwbob6QBGciaIgZT3OeC0fLAQDmVCPN6a5ia0DoRo4dzuNzCGV41glLrgHp6TlsqG71Lwk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在自审阶段它也可以发现遗留的问题，这也是它跑得久的原因之一，但是出来的东西就很稳，不需要怎么改。

有时候慢就是快，任务的总体效率得到了比较大的提升。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8bc809be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPF8icWqEe2PSXnkSA4ic68eQZnicliaTmGPU8pSoU8ia6iaqER88k0VJgHD29SRzA0ncjYOVRp9pM7361qVCtO7QbjSyV5yuoZnb6fL8I8O1ZaR5o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这是提示词：

PROMPT

“黑洞入侵小城市”小游戏

7 行 · 上下滑动 ↕

【角色与目标】

你是资深 Three.js 游戏开发工程师。一次性交付一个完整可玩的竖屏 3D 黑洞吞噬游戏

（玩法对标 Homa《All in Hole / 全部进洞》与 Hole.io 的吞噬模式）。

禁止只给框架、伪代码或分阶段方案，必须输出全部实现代码，拿去就能玩。

【硬性工程约束】

1. 交付物是唯一一个 index.html：HTML/CSS/JS 全部内嵌，仅通过 importmap 引入

Three.js（<https://unpkg.com/three@0.160.0/build/three.module.js）；>

除 Three.js 外零外部依赖、零外部资源文件，双击本地打开即可离线运行。

2. 所有模型用几何体程序化拼装，所有音效 WebAudio 合成，图标用内联 SVG / Canvas 绘制；

禁止引用任何图片、音频、glb 文件。

3. 禁止 TODO、禁止省略、禁止"此处同理"式偷懒；写完先自查再交付。

4. 性能目标：中端手机 60fps，draw call ≤ 300。

【场景：程序化低多边形糖果色城市】

- 12×12 街区网格，每街区约 14×14 单位，街区间宽 6 的马路构成路网；世界边缘用矮围挡挡住。

- 地面：人行道浅灰紫 0xE8E4F0；马路淡紫 0xB9A8D6；车道白色虚线（小长条 PlaneGeometry 排列）；

路口白色斑马线（每组 5 条横条）。

- 建筑（盒子拼装、底部贴地、同街区不重叠、随机朝向四选一）：

a. 粉色公寓 0xE8A0A4：3~5 层、每层高 3，正面深色窗+白框，侧面挂紫色消防梯

   （横向平台+竖爬梯）和阳台栏杆；

b. 蓝色圆筒大楼 0x7FA8E8：CylinderGeometry 半径 5~7、高 12~20，顶部浅色圆盘；

c. 彩色小楼：紫 0xA08AD8 / 黄 0xE8C86A / 橙 0xE89A5A，2~3 层，平顶+空调外机小盒子或山形屋顶；

d. 灰白办公楼 0xD8D4E0：4~8 层；

e. 地标（全城仅一座，城市正中心）：蓝色分段摩天塔——5 段圆柱（半径 6、每段高 12、

   段间深色环缝 0x4A6AA8），总高约 60，顶端浅色圆顶。

- 街道物件：黑色小人行人（胶囊身+球头，高约 1.2，沿人行道随机游走、到路口转向）、

路灯（深灰杆+暖黄灯头）、蓝色隔离桩 0x3A5AD8（高 2 圆柱）、银色链条路障

（两个灰色配重块+一串小盒子模拟垂链）、红色消防栓、深灰井盖圆片、

树（深棕干+双层绿色圆锥 0x5AA04A / 0x4A8A3E）。

- 车辆沿车道匀速 6 移动、路口随机转向：灰色小轿车、黄色出租车 0xE8D04A（顶带白牌）、

白色救护车（红条纹+红蓝小灯）、红色轿车 0xC84A4A；车身=盒子+车顶+四个黑色圆柱轮。

- 所有可吞物体注册进全局数组 swallows：{ mesh, diameter, xp, tier, alive }；

地面标线、井盖等静态装饰不可吞。

【主角：拟人化黑洞】

- 初始半径 2.0，贴地滑动，移动速度 8 单位/秒。

- 造型四件套：

a. 洞沿：亮橙 0xFF8A00 环圈（外径=半径×1.12，环宽=半径×0.18），微凸起立体感；

b. 洞体：深红 0x5A0E0E 向下凹陷的视觉（开口朝上的倒圆锥+中心更深的 0x3A0606 渐变圆盘），

   要看出"洞有深度"；

c. 眼睛：两颗白球（半径=洞半径×0.16，黑瞳孔为其 0.45 倍）趴在洞沿，

   间距=洞半径×0.5，整体朝移动方向偏转；待机每 3~5 秒眨眼（y 压到 0.1、0.12 秒）；

   吞噬瞬间瞳孔放大 1.3 倍；

d. 舌头：粉 0xE87A8A 压扁胶囊躺在洞底，待机缓慢起伏，吞噬时向前一伸（0.2 秒）缩回。

- 黑洞上方 2.5 单位漂浮标签（CanvasTexture Sprite，始终面向相机）：

白底圆角、深色粗体 "LVL {n} Player"，下面一条经验条（深灰底槽+蓝色 0x35C8F0 填充）。

【操作】

- 触屏：任意位置按下出现虚拟摇杆（半透明外圈+白色内点，最大偏移 60px），松手消失；

- 桌面：WASD / 方向键等效；

- 相机：PerspectiveCamera FOV 45、俯角 55°，距离=黑洞半径×9，阻尼跟随（lerp 系数 3×dt）；

黑洞每升一级相机距离上一档（1 秒平滑过渡）；黑洞不可越出城市边界。

【吞噬系统（手感核心，严格按参数实现）】

- 判定：物体中心与洞心水平距离 < 洞半径×0.8 且 物体直径 ≤ 洞直径×1.15 → 吞噬；

不可吞的大物体与黑洞软碰撞：黑洞被推挤、速度降为 40%；

- 普通物体吞噬动画 0.5 秒三相位：

1. 0~0.15s 物体向洞心倾斜 30°、水平插值移向洞心、材质渐变半透明红

  （color lerp 到 0xE84A4A、opacity 降到 0.35，克隆材质避免污染共享材质）；

2. 0.15~0.4s 下坠 1.5 单位、缩放到 0.05、绕自身轴转 90°；

3. 0.4~0.5s 移除并 dispose 非共享资源。

- 同步反馈：洞口扩散橙色冲击环（0.4 秒放大到 1.8 倍+淡出）；黑洞整体 scale 弹到 1.06

再回弹（0.25 秒果冻感）；骷髅计数 +1；

- 吞建筑（tier≥4）：整栋楼绕底部边缘轴向洞心方向倒塌 75°（1.0 秒 easeIn），再下沉缩入洞中

（1.0 秒）；地标塔特殊处理：竖直陷入洞中、自上而下逐段下沉——每段 0.4 秒下沉一段高度

并轻微抖动，5 段共约 2 秒，吞完全城只剩大坑；吞建筑时 camera shake（幅度 0.15、0.3 秒）、

骷髅计数 +5。

【成长与升级】

- XP 曲线：xpNeed(n) = round(80 × 1.35^n)，n 从 1 开始；

- 物体六档（diameter=近似包围盒直径）：

tier1 行人/隔离桩/消防栓 d≈0.8~1.2，xp 5~8；

tier2 树/链条路障/路灯 d≈1.5~2，xp 12~18；

tier3 轿车/出租车/救护车 d≈2.2~2.6，xp 25~35；

tier4 两层小楼 d≈5，xp 120；

tier5 公寓/办公楼/圆筒大楼 d≈8~12，xp 400~900；

tier6 地标塔 d≈13，xp 3000；

- 升级触发：半径 ×1.25（果冻式 overshoot：1→1.35→1.25，0.5 秒）；居中弹出 "SIZE UP!"

漫画爆炸贴纸（内联 SVG：蓝色爆炸星框+黄色粗斜体+白描边，0.35 秒弹入、停 0.8 秒淡出）；

LVL 标签更新、相机拉远、舌头弹动庆祝；

- 数值锚点：开局吃 8~10 个 tier1 升到 LVL 3，约 25 秒吃掉第一栋小楼（对齐录屏 LVL 3→4 节奏），

约 2 分钟具备吞地标能力。

【HUD 与流程】

- 右上角：内联 SVG 骷髅图标+白色计数（黑底半透明圆角胶囊）+ 静音按钮（SVG 喇叭）；

- 开局引导：箭头指向最近的 tier1 物体+文案「拖动摇杆，吞噬一切！」，首次吞噬后消失；

- 结算：吞掉地标塔后弹出——本局吞噬总数、最高等级、用时，「再来一局」按钮完整重置场景与黑洞。

【音效（WebAudio 全合成，禁止外部文件）】

- slurp：0.18 秒下滑正弦（600→180Hz）+ 白噪声脉冲，音调随物体 tier 增大而降低；

- 吞建筑：0.5 秒低频轰隆（60Hz 三角波+噪声）+ 碎裂高频噪声簇；

- SIZE UP：上行双音 C5→G5 方波短音+一声号角；

- BGM：轻快循环琶音（C 大调 I-V-vi-IV，音量 0.08），静音按钮控制主 GainNode；

- 首次 pointerdown 后再 resume AudioContext。

【性能】

- 静态建筑/地面装饰按材质合并几何或 InstancedMesh；阴影仅平行光、shadow camera 跟随黑洞；

动画结束的物体完整 dispose（共享资源除外）；URL 参数 ?fps=1 显示 FPS 与 draw call。

【交付与自查（必须执行）】

1. 输出完整的 index.html 全文，不分段省略；

2. 交付前逐条自查：离线打开无报错 / 黑洞四件套齐全（橙圈+深红洞+眼睛+舌头）/

LVL 标签与经验条跟随黑洞 / 六档物体从小到大逐级解锁 / 吞噬四连反馈

（倾斜吸入→红蒙版→缩小消失→橙冲击环）/ 建筑倒塌指向洞心、地标塔逐段下沉约 2 秒 /

SIZE UP 贴纸+洞口可见变大+相机拉远 / 骷髅计数增长 / 摇杆跟手 / 无穿模；

3. 自查发现的问题直接修完再交付，最后附 50 字以内运行说明。

**「最后」**

体验完Step 5，我感觉它还是有一些小瑕疵。

比如碰到哈尔的城堡这种超高复杂度结构，或者需求给得比较模糊，它还是会下意识做减法，跟海外最顶尖的旗舰模型相比，有一定的差距（毕竟比分上也有差距）。

但优点是指令遵循度高，长程任务稳（拒绝雷霆大思考），审美也不错，还省Token。

从上周的 HungerG 让我感觉有点偏科，到今天正式版给我的惊喜，其实也就隔了一周。

有点《三国志》里鲁肃再见吕蒙，感叹士别三日，即更刮目相待的感受。

有时候，不是说看现在你站在哪里，而是正朝着什么方向前进。

这次Step 5的进步确实非常明显，让我感受到了他的野心。

继续进步吧，我等着看 Step 5 真正拿到"封号斗罗"的那一天！

上周 HungerG 你猜中阶跃了吗？你觉得它在国产模型里能排第几？欢迎评论区聊聊～

我是袋鼠帝，一个致力于帮你把AI变成生产力的博主。我们下期见～

能看到这里的都是凤毛麟角的存在！

如果觉得不错，随手点个赞、在看、转发三连吧~

如果想第一时间收到推送，也可以给我个星标⭐

谢谢你耐心看完我的文章～

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6c70a139&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkwMzE4NjU5NA%3D%3D%26mid%3D2247523224%26idx%3D1%26sn%3D97fedd849df04631dbab7d2cdda8f3cc)
