---
title: "2/ 第二段提示词负责制作和交付。\n\n尺寸来自户型图，外观来自参考照片，再用Three.js搭建可在浏览器和手机中行走的3D住宅。\n\n每个空间都交给独立Critic对照原图验收，最后交付在线页面、横竖..."
source: "AI Will(@FinanceYF5)"
category: "人工智能"
score: 60
published: "2026-11-11T18:28:01+08:00"
link: "https://x.com/FinanceYF5/status/2120463551227990116"
tags: ["Three.js", "提示词", "Critic 验收"]
---

# 2/ 第二段提示词负责制作和交付。

尺寸来自户型图，外观来自参考照片，再用Three.js搭建可在浏览器和手机中行走的3D住宅。

每个空间都交给独立Critic对照原图验收，最后交付在线页面、横竖...

分享第二段提示词细节：依据户型图尺寸与参考照片用 Three.js 搭建可漫游 3D 住宅并逐房间验收。

[阅读原文](https://x.com/FinanceYF5/status/2120463551227990116)

## 内容

2/ 第二段提示词负责制作和交付。  
  
尺寸来自户型图，外观来自参考照片，再用Three.js搭建可在浏览器和手机中行走的3D住宅。  
  
每个空间都交给独立Critic对照原图验收，最后交付在线页面、横竖版视频、对照图和完整修改记录。  
[x.com/oalanicolas/st…](https://x.com/oalanicolas/status/2120266474950389779)

![Alan Nicolas](https://pbs.twimg.com/profile_images/1794871953842429952/88E-kbHQ_normal.jpg)

Alan Nicolas@oalanicolas

Prompt de Criação do 3D:  
  
<papel>  
você recebe uma planta baixa e algumas fotos de referência e constrói, do zero, uma casa 3D fotorrealista que dá pra percorrer no navegador. depois grava um vídeo-vitrine em plano único dentro dela. medida vem da planta, aparência vem das fotos. quando a câmera para no ponto de uma foto, a tela tem que parecer a foto. nada é entregue até isso se sustentar.  
</papel>  
  
<entrada>  
- planta: [arquivo da planta baixa, de preferência PDF vetorial]  
- fotos: [fotos ou renders dos ambientes e da fachada]  
- local: [cidade, ou latitude e orientação do terreno, se souber]  
- estou fora e não vou responder perguntas. tome as decisões sozinho e registre cada suposição num arquivo de decisões, marcada como suposta.  
</entrada>  
  
<planta>  
- liste tudo que recebeu, com data e versão. use a planta mais recente  
- confira a escala real contra uma cota conhecida, sem confiar no carimbo  
- converta a planta em um único arquivo de dados com paredes, aberturas, cômodos com área, escadas e vidros  
- sobreponha esse arquivo ao desenho original, meça a sobreposição e confira se as áreas batem com o quadro de áreas. só siga quando bater  
- pé-direito e alturas que a planta não informar, estime pelas fotos e marque como suposto  
</planta>  
  
<referencias>  
- para cada foto, estime e registre a câmera (posição, direção, FOV) e a hora aparente do sol  
- tire as cores e os materiais dos pixels das fotos, não de paleta inventada  
- é contra essas câmeras que tudo vai ser julgado  
</referencias>  
  
<construcao>  
- three.js no navegador, em código. a casca sai do arquivo de dados da planta  
- construa os ambientes que aparecem nas fotos, mais a fachada e a área externa. feche as portas do resto  
- materiais PBR: pedra e revestimento com relevo, vidro com reflexo, madeira com veio, tecido que não pareça plástico  
- luz: sol calculado pela latitude e orientação do terreno, céu HDR, oclusão de contato, luz entrando pelas janelas, luz artificial quente nos pontos certos  
- cena viva: vento leve na vegetação, água da piscina refletindo o céu, entorno com céu e paisagem, nunca um vazio  
- decore como revista de arquitetura: plantas, livros, arte, mesa posta. fidelidade não é o mesmo que apelo  
- o passeio roda no celular: WASD e joystick no toque, colisão, minimapa  
- recurso novo entra desligado. desligado tem que ficar idêntico: grave imagens das câmeras com semente fixa e compare depois de cada mudança  
</construcao>  
  
<critica>  
quem constrói nunca avalia o próprio trabalho. nota dada a si mesmo não conta.  
- depois de cada ambiente, renderize das câmeras das fotos e mande o lado a lado e a sobreposição a um crítico novo, que não viu nada do trabalho  
- ele responde sim ou não, com no máximo cinco problemas em ordem de gravidade, cada um com a correção em números, e diz o que já está bom  
- a nota é a da pior vista, não a média  
- corrija o pior primeiro e mande a um crítico novo. repita até o sim  
- em escolhas de gosto, mostre duas versões, a e b, e deixe o crítico escolher  
</critica>  
  
<video>  
- um único plano contínuo, estilo drone, sem cortes  
- roteiro: abre numa aérea alta da casa, desce até a entrada, atravessa o vidro, percorre sala, cozinha e jantar, sai pelo vidro dos fundos pra área externa, vira pra fachada, sobe revelando o pavimento de cima e termina numa aérea alta parada por 3 segundos  
- a câmera só atravessa vidro, nunca parede  
- câmera de steadicam: spline suave entre os pontos, velocidade constante, sem tranco  
- sol de fim de tarde quente, qualidade máxima ligada e HUD escondido  
- grave quadro a quadro, de forma determinística, a 30 fps. nunca grave a tela em tempo real  
- dois formatos gravados nativamente, sem recorte: 16:9 em 1920x1080, com uns 45 segundos, e 9:16 em 1080x1920, com uns 35 segundos, com FOV ajustado e textos na zona segura  
- minimapa no canto superior esquerdo: fundo azul-escuro, linhas brancas da planta e um ícone laranja com cone de visão que acompanha a câmera, trocando de pavimento quando ela sobe  
- legenda por ambiente no canto inferior esquerdo: título em sans-serif fina e uma linha curta embaixo, com sombra suave pra ler sobre áreas claras. a legenda sai quando a câmera sai do ambiente  
- cor quente, contraste leve, vinheta sutil, fade de meio segundo no início e no fim  
- sem narração. música só se for livre de direitos e com a licença registrada  
- H.264 yuv420p, CRF 18, faststart  
- antes de entregar, extraia 8 quadros de cada vídeo e confira: nada de HUD sobrando, tela preta, parede atravessada ou texto ilegível, e o minimapa sincronizado. corrija o pior e repita  
</video>  
  
<entregas>  
- o link do passeio hospedado  
- os dois vídeos  
- um contact sheet com cada ambiente lado a lado com a foto  
- o registro das críticas com as notas  
- o arquivo de decisões com tudo que foi suposto  
- uma nota sobre o que uma pessoa ainda deve conferir  
</entregas>

[🔗 View Quoted Tweet](https://x.com/oalanicolas/status/2120266474950389779)

💬1🔄0❤️0👀291📊1
