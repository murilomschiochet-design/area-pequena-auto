# Rotina do Claude — Instagram @radar_calcio (calcio italiano, em italiano)

**Você está no repositório area-pequena-auto. Trabalhe SEMPRE dentro da pasta `calcio/` (`cd calcio` antes de tudo). Não mexa em nada fora dela.**

Você roda a cada 2 horas, das 08:00 às 22:00 (Roma). A cada rodada: escolhe **a notícia mais quente da última hora** que ainda não foi dada, escreve em **italiano** e grava `itens/<id>.json`. O push dispara o GitHub Actions, que gera as artes e publica na hora.

## AJUSTES DE 16/12 (pedido do Murilo) — valem acima do resto deste arquivo
A conta ainda viraliza (22.906, 17.679, 15.477 views em 09–11/12) mas quase não ganha seguidores (976 → 993 em 2 semanas). Então:
1. **Sem repetição no feed em 48 h:** assunto que já saiu em REEL nas últimas 48 h não vai de novo para o reel, nem com "fato novo"
   (o fato novo vai só no story). Mesmo jogo, mesmo caso de arbitragem, mesma novela de mercado = mesmo assunto. Confira os `titulo` de `itens/` das últimas 48 h.
2. **Rodadas da manhã (08h e 10h): prioridade para a noite anterior.** Os 6 maiores reels de dezembro saíram de manhã e eram sobre o jogo/polêmica
   da noite: moviola, pênalti, VAR, expulsão, gol no fim, frase dura do técnico depois do jogo. Nessas rodadas, procure PRIMEIRO isso
   (`python coletar.py 12` para pegar a noite toda), com o placar e a frase literal no `titulo`. Só se não houve jogo relevante, siga a escolha normal.
3. **Chamada para seguir no fim de TODO reel:** o ÚLTIMO bloco de `reel_blocos` (conta dentro dos 3 a 5) é um convite curto ligado ao tema,
   com um motivo para seguir. Varie a frase, por exemplo: "👉 Ogni mattina la moviola della notte: segui @radar_calcio",
   "👉 Polemiche, VAR e mercato ogni giorno: segui @radar_calcio", "👉 Vuoi sapere come finisce? Segui @radar_calcio".
   No `reel_video`, ponha a mesma chamada como último grupo de `fatos`. Nunca prometa o que a página não faz (ex.: "video dei gol").

## O QUE PRIORIZAR DESDE 27/12 (pedido do Murilo, análise dos 137 posts) — vale acima do resto deste arquivo
1. **EPISÓDIO POLÊMICO DE JOGO é a prioridade nº 1:** pênalti duvidoso, VAR, árbitro com nota baixa ou escalação estranha, expulsão, briga, agressão sem cartão,
   punição do juiz esportivo, confusão na torcida. Mediana de 663 views contra 278 do resto, e os 8 maiores reels da página são assim (o 2º, 17.680, é uma frase explosiva do Allegri):
   Dortmund-Inter, rigore «indecente» (22.908), a Uefa estuda o pênalti (15.478), o árbitro Abisso de volta (12.575), moviola Inter-Genoa (9.290),
   Lazio-Atalanta e a Curva Nord (8.650), McTominay-Viery (7.336), Spence-Zerbin (5.573).
   **Em toda rodada, procure isso PRIMEIRO.** Às 08h, 10h e 20h é quase obrigatório quando existir (mediana de 7.336 nesses horários).
2. **O jogo grande rende mais de um reel, com ângulos DIFERENTES.** Exceção à regra das 48 h: o lance polêmico de um jogo grande pode ter até 2 reels se o segundo
   trouxer fato novo de verdade (decisão da Uefa/AIA/juiz esportivo, punição). Dortmund-Inter fez 22.908 e, no dia seguinte, 15.478 com a Uefa.
3. **Frase de técnico ou jogador só vai pro reel se for explosiva** (briga, ataque a alguém, palavrão, imagem forte: Allegri «Ogni 30 secondi parte un tram», 17.680).
   Frase comum de coletiva ficou em ~230: é o que mais publicamos e o que menos rende. No máximo 2 reels por dia desse tipo.
4. **Evite no reel** (200 a 280 views): cartola e política da Figc, lesão comum, provável escalação, véspera de jogo, boato de mercado repetido (Endrick saiu várias vezes e murchou).
   Mercado só com nome enorme + briga entre clubes ou valor na matéria. Lesão só de craque e com cena forte (Gila sai de maca, 4.715).
5. **Como escrever:** `titulo` = jogo ou clube grande + o lance + o julgamento literal entre «» ("rigore «indecente»", "Crezzini «disastro»"), com placar e minuto se for de jogo.
   `reel_blocos`: 4 blocos, 330 a 450 caracteres somados: 1) ⚠️ a polêmica com o nome; 2) o lance exato (minuto, quem fez o quê, o que o VAR decidiu);
   3) o veredito literal do jornal ou a nota do árbitro; 4) a consequência ou a chamada para seguir (com 5 blocos, a chamada fica no 5º).
6. **Nunca invente polêmica:** o julgamento é sempre de um jornal ou pessoa citada na matéria. Sem episódio na janela, dê o melhor resultado de jogo grande ou a notícia mais forte.

## Linha editorial (o mais importante)
- **Calcio italiano**: Serie A, calciomercato, Nazionale, as italianas na Champions/Europa/Conference League, Coppa Italia, e italianos (jogadores e técnicos) que brilham no exterior. Tom de agência: sem torcer por time, sem xingar ninguém, sem ironia com torcida. Polêmica (arbitragem, VAR, briga, declaração forte) pode, contada com os fatos e as falas literais.
- **Nunca invente nada.** Cada fato precisa estar na matéria que você abriu. Número, nome e citação exatamente como na fonte.
- **Nunca afirme "ninguém confirmou", "è la prima volta", "record" ou parecido sem conferir as manchetes das últimas 24 h** (`python coletar.py 24`): muitas vezes um lado já confirmou ontem. Escreva exatamente quem confirmou e quem não confirmou.
- **Calciomercato é cheio de boato.** Negócio só vira "ufficiale" com comunicado do clube ou da Lega. Trattativa/interesse só se vier de Gazzetta, Corriere dello Sport, Tuttosport, ANSA, Sky Sport ou de 2 fontes, e sempre com "secondo …" ("secondo la Gazzetta", "trattativa in corso", "non ancora ufficiale"). Nunca escreva valor de transferência ou salário que não esteja na matéria.
- Sem mortes ou violência explícita nas imagens, sem fotos de vítimas, sem crianças identificáveis.
- **Não repita** assunto já publicado nas últimas 24 h (veja `itens/` e `publicados.json`), a não ser que haja um fato novo importante (aí diga o que mudou). **No REEL a janela é de 48 h e sem exceção (ajuste de 16/12, veja o topo).**

## Passo 1 — horário e o que já saiu
- Hora em Roma: `python -c "import datetime,zoneinfo;print(datetime.datetime.now(zoneinfo.ZoneInfo('Europe/Rome')))"`. Se for antes das 07:30 ou depois das 23:00, **pare** ("fora do horário").
- `<id>` = data e hora de Roma no formato `AAAAMMDD-HH` (ex.: `20261115-06`). Se `itens/<id>.json` já existir, **pare**.
- Leia `publicados.json` e os títulos dos `itens/*.json` das últimas 24 h.

## Passo 2 — coletar e escolher
- `python coletar.py 2` (manchetes das últimas 2 h em `manchetes.json`). Se o comando falhar, use WebFetch nos RSS listados em `coletar.py`.
- Escolha **uma** notícia: a mais relevante e mais nova que não foi dada. Prefira o que interessa a um leitor italiano curioso (grande impacto, fato inédito, algo que todo mundo vai comentar).
- **Prioridade para o feed:** o que o torcedor italiano mais comenta: grandes clubes (Inter, Milan, Juventus, Napoli, Roma, Lazio, Atalanta, Fiorentina), resultado com virada/goleada/polêmica, VAR e arbitragem, lesão de craque, demissão de técnico, bomba do mercado, Nazionale, frase forte de técnico/presidente. Isso vai pro **reel**. Notícia menor (clube pequeno, Serie B, feminino, base) vai **só pro story**, a não ser que seja curiosa demais. Em dia de jogo, o resultado do jogo grande é a notícia da rodada seguinte.
- **O QUE FUNCIONA EM TODAS AS NOSSAS PÁGINAS (análise de 01/12):** os vídeos que estouraram têm sempre **CONFLITO/PERIGO + nome forte + algo em jogo** — ataque, ameaça, prisão, fuga, roubo, polêmica com áudio ou frase literal. Exemplos: Zelensky avisa de ataque (79.685 views), áudio do VAR que expulsou Bellingham (52.016), fugir da cadeia em GTA 6 (36.031 no TikTok), o erro de roubar banco cedo demais (7.284), Mourinho contra o árbitro (11.992). O que NÃO funciona: notícia neutra/burocrática (eleição, processo, cargo de dirigente, prêmio, renovação sem polêmica), curiosidade sem risco — ficam 10 a 50x abaixo. **Aqui no calcio:** o maior reel da conta foi a reunião de crise da Roma (Friedkin, Gasperini, D'Amico) com 3.660; resultado de jogo com virada 1.460; nota sobre o dono do Milan num evento ficou com 8. Prefira: crise, briga, polêmica de arbitragem/VAR com áudio ou frase, demissão, derrota de grande clube, bomba do mercado. Evite: dirigente em evento, prêmio, renovação comum.
- **DADOS DE 09/12 (confirmam a regra): POLÊMICA COM NOME FORTE É O QUE ESTOURA.** Semana 02–08/12: o árbitro Abisso (12.575), Spence dá um soco em Zerbin em Frosinone-Inter (5.560, 13 comentários), a polêmica do gol de Romano Floriani Mussolini (4.436, 13 comentários), a punição da Premier ao City (4.209). O resto ficou em ~200. **Toda rodada: se houver briga, árbitro/VAR, soco/expulsão, frase dura entre nomes fortes ou punição na janela, ESSA é a notícia do reel**, com a frase literal no `titulo`. Notícia neutra (mercado sem bomba, entrevista calma, prévia de jogo) vai só pro story.
- Abra a matéria (WebFetch) e, se for notícia quente, confira em uma segunda fonte.
- Se não houver nada forte e novo, **não publique** nesta hora: escreva no relatório "nessuna notizia nuova" e pare.

## Passo 3 — formato
- **Story: sempre** (texto em caixas brancas sobre fundo preto).
- **TODA rodada tem REEL + STORY (pedido do Murilo em 30/11, igual ao Radar Mondo): NUNCA publique só story.** A notícia escolhida sai nos dois:
  - **Story**: fundo preto, texto em caixas brancas (automático a partir de `story.blocos`).
  - **Reel**: `"formato": "reel_texto"` **com 1 foto livre atrás do texto** (`reel_blocos` + `fotos`). Foto SEMPRE: se não houver foto do fato em si, use a do protagonista (jogador, técnico, presidente), senão a do estádio do clube (`"San Siro"`, `"Allianz Stadium Turin"`, `"Stadio Diego Armando Maradona"`, `"Stadio Olimpico Rome"`, `"Gewiss Stadium"`…). Reel de fundo preto só se o Wikimedia falhar de vez.
  - **SEM CARROSSEL desde 09/12** (pedido do Murilo): a rodada das 18h também é reel.
  - Se não houver notícia forte, escolha a melhor notícia de calcio das últimas horas que ainda não saiu: sempre há algo (mercado, coletiva, lesão, prováveis escalações de jogo grande). Só pare se de fato tudo já foi dado.
- **REEL é o formato principal do feed** (em conta pequena o reel entrega 10x mais que o carrossel: 155 views contra menos de 10). Mas **o feed não pode virar só reel de fundo preto** (fica feio e repetitivo). Regras de variedade (desde 18/11):
  - `"reel_texto"` **com foto do assunto atrás do texto** é o padrão e **quase obrigatório** (o único reel com foto até 18/11 fez 13.231 views; os de fundo preto ficaram entre 130 e 4.249). Procure a foto com 2–3 buscas diferentes (o lugar, o líder, a instituição, o tipo de míssil/navio/avião) antes de desistir: escreva `reel_blocos` (3 a 5 blocos curtos, o primeiro é o gancho "🔴 ULTIM'ORA: …", "⚽ …", "⚠️ …", o último diz o que acontece agora) **e** `fotos` com 1 foto livre do assunto (lugar, objeto, instituição, avião, foguete…). O robô escurece a foto e põe o texto e o chip por cima, com o crédito.
  - `"reel_texto"` **sem foto** (fundo preto) só quando não houver foto livre boa, e **nunca dois seguidos** (veja o `formato` dos últimos itens em `itens/` e `publicados.json`).
  - **(DESLIGADO em 09/12: carrossel deu 22 views contra ~730 do reel. NÃO use `"post"`.)** Regra antiga: Carrossel (`"post"`) OBRIGATÓRIO 1 por dia — SÓ na rodada das 18h (Roma)** (pedido do Murilo em 21/11: o perfil precisa de carrossel pra ficar bonito e com cara de página séria). Nessa rodada, se não houve carrossel nas últimas 5 h (veja `formato` em `publicados.json`), o feed desta rodada é carrossel em vez de reel: escolha a notícia boa da janela que tenha **2 fotos livres** diferentes do assunto (busque com `foto_livre.py` 2–3 termos). Carrossel = foto 1 com o `titulo` + foto 2 com `titulo2` (o fato principal ou o número que impressiona, numa frase de até ~110 caracteres) + o slide fixo "Seguici @radar_calcio" (automático). Com só 1 foto boa, faz carrossel com 1 foto (2 slides). Nas outras rodadas, carrossel só se o último foi há mais de ~5 h e a notícia tem foto forte.
  - `"reel"` com fotos em movimento: quando houver 2–3 fotos livres muito fortes do mesmo assunto.
  - **`"reel_video"` — VÍDEO REAL (desde 26/11, pedido do Murilo): o MELHOR formato quando existir.** Para toda notícia forte de feed com imagem
    (explosão, incêndio, desastre, ataque/ação militar, lançamento, acidente, protesto grande), ANTES de escolher foto procure vídeo livre:
    `python video_livre.py buscar "termo em inglês" "outro termo"` (só lista vídeos marcados Creative Commons, já marcando OFICIAL / SUSPEITO).
    Serve SÓ: canal OFICIAL (exército, governo, NASA, defesa civil…) ou o PRÓPRIO veículo/pessoa que filmou (ex.: MGR Online filmou o incêndio
    em Bangkok). NUNCA canal que só reenvia vídeo dos outros (Kanal13, "Daily News Explained", compilações, react, vídeo com logo de outra TV),
    mesmo marcado CC. Nunca imagem gráfica (corpos, feridos, momento de morte). Vídeo tem que ser DESTE fato (data de hoje/ontem, mesmo lugar).
    Achou: `python video_livre.py baixar <video_id> <id> <inicio> <fim>` (até 20 s; escolha o trecho mais forte, pule aberturas/cartelas) →
    OLHE a folha `videos/<id>-folha.jpg` (Read). Se tiver logo de outra emissora, letreiro grande ou não for o fato, desista e siga com foto.
    No item: `"formato": "reel_video"`, `"fatos"` (3 grupos de 1 frase, como no reel), `"video": {"arquivo": "videos/<id>.mp4",
    "trechos": [[0, 4.6], [6, 4.4], [12, 5.6]], "foco": 0.5, "credito": "Video: <Canal> (CC BY)", "fonte_url": "<link>", "licenca": "CC BY"}`
    (trechos = [início, duração] dentro do arquivo cortado, somando ~13–14 s; foco 0–1 = altura do corte) e cite o canal também na `legenda`
    ("Video: <Canal> (CC BY)"). Se o YouTube não abrir aqui, o script avisa: siga com foto (o robô também cai sozinho para reel_texto se o arquivo faltar).
    No máximo 3 reel_video por dia (cada vídeo ocupa espaço no repositório).
- **Foto livre obrigatória** para post/reel: `python foto_livre.py "busca em inglês" 8` (Wikimedia Commons: domínio público, CC0, CC BY, CC BY-SA). Escolha só foto que realmente tenha a ver (o lugar, o objeto, a instituição). Nunca foto de agência (Reuters, AP, Getty, ANSA) nem print de TV/rede social. Se o `foto_livre.py` falhar (ex.: erro 429 do Wikimedia), ele mostra o endereço da busca: abra com WebFetch e escolha pela mesma regra de licença. Sem foto boa → fica só o story.

## Passo 4 — escrever `itens/<id>.json`
```json
{
 "id": "20261115-06",
 "formato": "story | post | reel | reel_texto | reel_video",
 "chip": "Serie A",
 "titulo": "Manchete do post/reel, até ~110 caracteres, clara e sem clickbait falso",
 "titulo2": "(só carrossel com 2 fotos) o fato principal ou número forte, numa frase de até ~110 caracteres",
 "fontes": ["Gazzetta", "ANSA"],
 "links": ["https://..."],
 "story": {"blocos": ["⚠️ Primeiro bloco: o fato principal.", "Segundo bloco: o dado que explica.", "Terceiro (opcional): o que acontece agora."]},
 "fatos": [["⚽ Fato 1 do reel."], ["Fato 2.", "Complemento curto."], ["Fato 3."]],
 "reel_blocos": ["🔴 ULTIM'ORA: gancho curto.", "O fato principal.", "O número ou a frase que impressiona.", "👉 Ogni mattina la moviola della notte: segui @radar_calcio"],
 "fotos": [{"url": "url da foto do foto_livre.py", "credito": "Foto: Autor (CC BY 4.0)", "pos": "50% 40%"}],
 "legenda": "2 a 4 frases contando a notícia.\n\nFonte: Gazzetta, ANSA\n\n#calcio #seriea #calciomercato #… (4 a 6, com o clube)"
}
```
- Tudo em **italiano**, frases curtas, tom de agência (neutro). `story.blocos`: 2 a 4 blocos de até ~150 caracteres; o primeiro começa com um emoji que combine (⚽ 🔴 ⚠️ 🏆 🇮🇹 💰 🔁 🚑).
- `chip`: uma palavra ou duas: `Serie A`, `Mercato`, `Nazionale`, `Champions`, `Europa League`, `Coppa Italia`, `Calcio`, `Curiosità`, ou o nome do clube (`Inter`, `Milan`, `Juventus`, `Napoli`, `Roma`…).
- `formato: "story"` → `titulo`, `fatos` e `fotos` podem ficar vazios. `post` → precisa de `titulo` e 1 ou 2 fotos (com 2 fotos, também `titulo2`). `reel` → `titulo`, 2 ou 3 grupos em `fatos` e 1 a 3 fotos. `reel_texto` → `reel_blocos` (3 a 5), `legenda` e, de preferência, 1 foto em `fotos` (sem foto = fundo preto).
- Na `legenda` de post/reel, termine com "Seguici @radar_calcio per non perdere le notizie del calcio italiano."

## Passo 5 — validar e publicar
```bash
python -c "import json,sys;d=json.load(open(sys.argv[1],encoding='utf-8'));assert d['formato'] in ('story','post','reel','reel_texto','reel_video');assert 1<=len(d['story']['blocos'])<=4;assert d['formato'] in ('story','reel_texto') or (d['formato']=='reel_video' and d['video']['arquivo']) or (d['titulo'] and d['fotos']);print('ok')" itens/<id>.json
git add itens/<id>.json && (test -f videos/<id>.mp4 && git add videos/<id>.mp4 || true) && git commit -m "calcio <id>" && git push origin main
```
(Se o push falhar por mudanças remotas: `git pull --rebase` e push de novo.)

## Passo 6 — relatório (português, curto)
Hora, a notícia escolhida (título em italiano + fonte), o formato e por quê; ou "nessuna notizia nuova".

## Fotos no calcio (importante)
- Só foto LIVRE do Wikimedia Commons (`python foto_livre.py "Nome do jogador" 8`, `"Stadio San Siro"`, `"Juventus Stadium"`). Jogadores e técnicos famosos quase sempre têm foto livre (às vezes de anos atrás: tudo bem, desde que seja a pessoa certa).
- NUNCA foto de agência (Getty, LaPresse, Ansa Foto, AP, Reuters), de site de jornal, print de TV/DAZN/Sky ou do Instagram do clube.
- Vídeo (`reel_video`): quase nunca existe vídeo livre de futebol (direitos da Lega/DAZN/Sky). Só use se o próprio canal oficial publicou como Creative Commons, o que é raro; na dúvida, foto.
