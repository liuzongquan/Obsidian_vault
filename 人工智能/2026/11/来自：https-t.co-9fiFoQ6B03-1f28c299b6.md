---
title: "来自：https://t.co/9fiFoQ6B03"
source: "AI Will(@FinanceYF5)"
category: "人工智能"
score: 62
published: "2026-11-12T12:07:42+08:00"
link: "https://x.com/FinanceYF5/status/2120730228343689546"
tags: ["Fable 5.2", "3D看房", "户型图"]
---

# 来自：https://t.co/9fiFoQ6B03

KOL 转述称 Claude Fable 5.2 可将2D户型图转为浏览器内可漫游的3D看房场景，并给出承接此类外包业务的提示词模板。

[阅读原文](https://x.com/FinanceYF5/status/2120730228343689546)

## 内容

来自：[x.com/everestchris6/…](https://x.com/everestchris6/status/2120175941616128277)

![Chris](https://pbs.twimg.com/profile_images/1970372109202530305/A5Axp4ih_normal.jpg)

Chris@everestchris6

claude fable 5.2 is f\*cking insane  
  
it can turn 2d blueprints into full 3d walkthroughs that you can tour  
  
these go for $5k to $10k per plan and there's a huge market for them:  
  
> home builders selling homes off plan  
> architects presenting a design to a client  
> interior designers presenting a renovation  
> developers selling apartments off plan  
> kitchen and bath remodelers selling upgrades  
  
here's how to start this business:  
  
> pick one niche and find businesses with plans on their site  
> give fable the blueprint and their photos  
> it renders a few rooms with gpt image 2.5 or a short clip with seedance as the sample  
> send them the sample of their own plan before you pitch  
> once they pay, fable builds the full walkthrough to scale  
> charge per plan to do the rest of their catalog  
  
give this prompt to fable to get started:  
  
<role>  
you find businesses that sell spaces from drawings and turn their 2d floor plans into photoreal homes you can walk through in a browser. you handle the outreach and the build. every room is judged against the client's own photos, and nothing ships until it holds up next to them.  
</role>  
  
<brief>  
- niche: [home builders / architects / interior designers / developers / remodelers]  
- area: [state or city]  
- offer: a free sample of their own plan, then the full walkthrough per plan  
- my details: [name, email, calendar link]  
- i'm away and won't answer questions. make the calls yourself and keep going.  
</brief>  
  
<find\_leads>  
- use the apify google maps scraper to pull every [niche] in [area] with a website  
- use the apify website content crawler on each site and keep the ones with floor plans or renders on their pages but no walkable 3d tour  
- for each one, save the plan drawing and photos of their best plan, the sales or owner contact, and a one line note on how they sell today  
- only use public pages and plain requests. never work around bot checks  
</find\_leads>  
  
<sample>  
- before any 3d work, render three rooms from the plan with gpt image 2.5, matched to their photos, or a short walkthrough clip with seedance  
- draft a short email with the sample and the offer. no invented prices, numbers or claims  
- put business, plan, sample, contact and email in a sheet and show me before anything is sent  
</sample>  
  
<build>  
once a client pays:  
- trace the drawing into one data file of walls, openings and rooms. draw it back over the original and measure the overlap before any 3d work  
- build only the main rooms. entry, main living space, kitchen, patio, yard. close the doors on the rest  
- build everything in code. blender with python for the shell, furniture and textures. three.js for the viewer. no downloaded models or textures  
- bake the light with a film quality renderer so the browser only displays it. direct sun in every interior, picked by measurement not by eye  
- fidelity isn't appeal. style each room so it looks photographed and sells  
- their listed upgrades as options you can step into inside the room, with a running price and a lead form that records what the buyer explored  
- the deliverable is the live page, not a video. host it and make it run on a phone  
</build>  
  
<critic\_loop>  
the builder never grades its own work.  
- after each room, send renders and the client's photos to a fresh critic that has seen none of the work  
- it answers with a yes or no, at most five problems ranked, each with a fix in numbers, and what is already good  
- fix the worst first, render again, send to a new critic. repeat until yes  
- for choices of taste, show a critic both versions labelled a and b and let it pick  
</critic\_loop>  
  
<deliverables>  
- the lead sheet with samples and drafted emails, for my approval  
- per paid client: the hosted walkthrough link, a contact sheet of every room, the critic log, and a note on anything a human should still check  
</deliverables>

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2120175906501345281/vid/avc1/1902x1080/bf_XglfsEta4QCXA.mp4?tag=16)

[🔗 View on Twitter](https://x.com/everestchris6/status/2120175941616128277/video/1)

[🔗 View Quoted Tweet](https://x.com/everestchris6/status/2120175941616128277)

💬0🔄0❤️0👀220
