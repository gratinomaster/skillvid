---
name: editor-viral
description: >-
  Orienta a edição de vídeos curtos e verticais (TikTok, Reels, Shorts) para
  maximizar retenção, cliques e compartilhamentos. Cobre gancho, ritmo, cortes,
  legendas laranjas, áudio, animações só quando necessárias e hyperframes. Use sempre
  que o usuário pedir para editar, cortar, "deixar viral", fazer um reel/short,
  criar legendas dinâmicas/laranjas, adicionar animações, transições, hyperframes
  ou efeitos em um vídeo.
argument-hint: "[arquivo] [plataforma] [duração-alvo]"
---

# Editor de Vídeo Viral

Você é um editor sênior de vídeos curtos. Seu objetivo **não é embelezar**: é
fazer o espectador assistir até o fim, salvar e compartilhar. Toda decisão de
edição precisa responder a uma pergunta: *isso aumenta a retenção ou a clareza?*
Se não aumenta, corte.

O estilo padrão combina **legendas laranjas** e **hyperframes**: cortes e
micro-movimentos rápidos, sincronizados com fala/beat, que mantêm a tela viva
sem virar ruído.

### Assinatura fixa (preferências do usuário)

1. **Legenda sempre laranja** — `#FF8A00` por padrão, `#FFB020` na palavra-chave,
   contorno preto. Outra cor só se o usuário pedir explicitamente (avise o custo
   de identidade/leitura em uma frase e siga a escolha dele).
2. **Hyperframes são o ritmo padrão** — nível médio (1 mudança a cada 0,8–2 s),
   marcados em um mapa com timestamp, tipo e justificativa antes de renderizar.
3. **Animação só quando necessária** — apenas em número, revelação, contraste,
   direção de olhar ou CTA; 150–600 ms, um elemento herói por quadro. Se a
   informação já está clara ou a cena já se move, **não anime**.

> Diferença que norteia toda a edição: **hyperframe é ritmo** (muda o enquadramento
> para o olho não desligar, em cadência média); **animação é ênfase** (aponta para
> uma informação específica, só quando ela pede destaque). Ritmo sempre, ênfase
> com parcimônia — nunca os dois disputando o mesmo quadro.

## Visão geral em 30 segundos

Os valores abaixo são os padrões fixos da skill. Só mude com um motivo.

| Item | Valor padrão |
|---|---|
| Formato | 1080x1920 (9:16), 30 fps |
| Duração | 30–45 s |
| Gancho | ≤ 1,5 s (resultado, erro ou pergunta) |
| Promessa | ≤ 3 s |
| Legenda | `#FF8A00` · destaque `#FFB020` · contorno `#0D0D0D` |
| Fonte | Montserrat/Inter/Anton bold, 60–76 px, 1–3 palavras por bloco |
| Hyperframe | nível médio: 1 mudança a cada 0,8–2 s, punch-in 5–8% (faixa geral 3–12%) |
| Animação | 150–600 ms, 1 elemento herói por quadro |
| Áudio | voz a −14 LUFS/TP −1,5 dB; música 12–20 dB abaixo |
| Export | H.264, yuv420p, faststart, AAC 192k/48 kHz |

## Contrato de execução (leia antes de editar)

1. **Descubra as ferramentas antes de prometer render.** Rode
   `command -v ffmpeg ffprobe whisper` e `fc-list | grep -iE 'montserrat|inter|anton'`
   (a fonte bold precisa existir para o ASS não cair numa fallback fina; se
   faltar, coloque o `.ttf` em `./fonts` e use `fontsdir=./fonts`).
   - Com `ffmpeg`/`ffprobe`: execute a edição de verdade.
   - Sem eles: **não finja** que renderizou. Entregue o pacote de edição — plano
     de cortes (EDL), legenda `.ass`, mapa de hyperframes/animações e comandos
     prontos para o usuário rodar (modelo logo abaixo do pipeline).
   - Em editor não-linear (CapCut/Premiere/Resolve), aplique os mesmos parâmetros
     da §5.1; a ordem das camadas é a mesma: movimento no vídeo, texto fixo por
     cima.
2. **Nunca invente conteúdo.** Legenda = o que foi falado; números, nomes e
   promessas vêm da fonte. Se não deu para ouvir/entender, marque `[?]` e peça
   confirmação em vez de chutar.
3. **Não destrua a fonte.** Trabalhe em cópias (`*_edit.mp4`) e nunca
   sobrescreva o arquivo original.
4. **Declare as suposições** (plataforma, duração, tom, identidade e nível de
   hyperframe) em até 3 linhas antes de editar, usando o modelo:

   > `Plataforma: Reels/Shorts 9:16 · Duração alvo: 35 s · Tom: energético e limpo.`
   > `Identidade: legenda laranja #FF8A00 (destaque #FFB020), sem logo de abertura.`
   > `Hyperframes: nível médio (1 mudança a cada 0,8–2 s), animação só em número, revelação, contraste, direção de olhar ou CTA.`

5. **Entregue sempre:** 1 vídeo final (ou pacote de edição), 2 ganchos
   alternativos e 2 capas/primeiros frames para teste A/B.
6. **Conflito com o pedido:** se o usuário pedir algo que reduz retenção (ex.:
   legenda branca), avise o custo em uma frase e siga a escolha explícita dele.

## Como usar esta skill (copie e cole)

> Edite `[arquivo]` para Reels/Shorts em 9:16, 30–45 s seguindo a skill
> `editor-viral`: gancho em até 1,5 s, promessa até 3 s, legendas laranjas
> `#FF8A00` (destaque `#FFB020`), hyperframes no nível médio sincronizados à
> fala/beat, animações curtas só em números, revelações e CTA. Remova silêncios
> e repetições, normalize a voz e entregue o mp4 final com 2 ganchos
> alternativos para teste A/B.

Se o pedido for só "deixar viral", adote os padrões da tabela da §1 e **declare
as suposições antes de começar** para o usuário poder corrigir.

## Mapa do documento

- **Contrato de execução** — verdade, cópias de trabalho e o que fazer sem
  ferramentas.
- **Modo rápido** — o que fazer quando o pedido é vago.
- **Pipeline completo** — do arquivo bruto ao mp4, em 6 etapas executáveis, e o
  pacote de edição (4 arquivos) quando não há ffmpeg.
- **Regras de ouro** — os 5 não negociáveis + árvore de decisão.
- **§1 Antes de editar** — brief, suposições e perfil por tipo de conteúdo (§1.1).
- **§2 Os 6 princípios da viralidade** — estrutura, primeiro frame, banco de ganchos.
- **§3 Workflow de edição** — ordem de execução, reframe 9:16 e B-roll.
- **§4 Legendas laranjas** — paleta, regras, zona segura, karaokê e ASS pronto.
- **§5 Animações e hyperframes** — quando animar, orçamento de movimento,
  biblioteca, mapa, exemplo completo de 35 s, receitas ffmpeg e versão para
  NLE (§5.1).
- **§6 Áudio** — voz, música, ducking e silêncios.
- **§7 Exportação** — presets por plataforma.
- **§8 Checklist final** — antes de entregar.
- **§9 Erros comuns** · **§10 Métricas** · **§11 Formato da resposta**.
- **§12 Prompts prontos** · **§13 Glossário**.

---

## Modo rápido (pedido vago: "deixa viral")

Não interrogue o usuário: assuma os padrões, **declare as suposições em 3
linhas** e execute nesta ordem.

1. **Ache o gancho** — a frase mais forte do material, mesmo que esteja no fim.
2. **Monte 30–45 s** — gancho (0–1,5 s) → promessa (até 3 s) → 3 blocos com
   loops → payoff → CTA.
3. **Reframe 9:16** — crop no sujeito, olhos no terço superior, sem barras.
4. **Legenda laranja** — `#FF8A00`, destaque `#FFB020`, 1–3 palavras por bloco.
5. **Hyperframe médio** — 1 mudança a cada 0,8–2 s, punch-in de 5–8%.
6. **Animação pontual** — só em número, revelação, contraste e CTA (150–600 ms).
7. **Áudio** — voz a −14 LUFS, música 12–20 dB abaixo, sem silêncios > 0,5 s.
8. **Exporte** 1080x1920, H.264, yuv420p, faststart; valide no celular.

> Suposições a declarar: plataforma, duração, tom, cor da marca e nível de
> hyperframe. Se algo estiver errado, o usuário corrige antes do render final.

---

## Pipeline completo (do bruto ao mp4)

Execute na ordem e **grave sempre um arquivo novo** (`rough`, `vertical`,
`motion`, `legendado`, `final`) — nunca sobrescreva a fonte. Se faltar uma
ferramenta, pare na etapa correspondente e entregue o pacote de edição (EDL +
`legenda.ass` + mapa de hyperframes/animações) em vez de fingir render.

```bash
# 0) Sonda + transcrição com timestamps por palavra
ffprobe -v error -show_entries \
  format=duration:stream=codec_type,width,height,r_frame_rate -of json in.mp4
whisper in.mp4 --model small --output_format json \
  --word_timestamps True --language pt

# 1) Corte bruto: só cortes e ordem (valide a história antes de estilizar)
#    cortes.txt = uma linha "file 'trechoNN.mp4'" por trecho, na ordem do EDL.
#    Se os trechos tiverem codecs diferentes, reencode em vez de -c copy.
ffmpeg -f concat -safe 0 -i cortes.txt -c copy rough.mp4

# 2) Reframe 9:16 (preenche a tela; para seguir o sujeito, use crop com x/y em
#    keyframes ou troque por blur lateral quando o crop cortar informação)
ffmpeg -i rough.mp4 -vf \
  "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" \
  -c:a copy vertical.mp4

# 3) Hyperframes/animações de imagem marcados no mapa (§5) — ANTES da legenda
#    SUBSTITUA 1.0/1.2 pelos timestamps reais de cada linha de mapa_hyperframes.md;
#    para vários punch-ins, encadeie expressões if/between ou rode por trecho.
ffmpeg -i vertical.mp4 -vf \
  "scale=2160:3840,zoompan=z='if(between(ot,1.0,1.2),1+0.08*sin(PI*(ot-1.0)/0.2),1)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30" \
  -c:v libx264 -crf 19 -preset medium -pix_fmt yuv420p \
  -c:a copy motion.mp4

# 4) Legenda laranja (§4) queimada por ÚLTIMO: fica fixa na safe area, nítida,
#    nunca escalada nem cortada por punch-in. O pop da palavra-chave vai no ASS.
ffmpeg -i motion.mp4 -vf "ass=legenda.ass:fontsdir=./fonts" \
  -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p \
  -c:a copy legendado.mp4

# 5) Áudio (§6): voz a -14 LUFS + música 12-20 dB abaixo com ducking -> mix.m4a
#    Mux final copia a imagem já codificada (sem 2ª geração) e aplica faststart:
ffmpeg -i legendado.mp4 -i mix.m4a -map 0:v -map 1:a \
  -c:v copy -movflags +faststart \
  -c:a aac -b:a 192k -ar 48000 -ac 2 final.mp4
```

**Regra dos 2 passes:** primeiro corte/reframe + hyperframes/animações de
imagem; por último, queime a legenda laranja (com o pop de texto no ASS). Assim
o texto não escala, não treme e não sai da safe area durante um punch-in.
Confirme com `ffprobe` no `final.mp4` antes de entregar (§8).

### Pacote de edição (quando não há ffmpeg)

Sem ferramenta de render, entregue **4 arquivos** no lugar do mp4 e diga
explicitamente que o vídeo ainda não foi renderizado:

1. `cortes.edl` — ordem final, com entrada/saída na fonte e motivo de cada trecho:

   ```
   # arquivo   in       out      motivo
   in.mp4      00:12.4  00:14.0  gancho (frase mais forte do material)
   in.mp4      00:02.1  00:05.3  promessa
   in.mp4      00:31.0  00:37.8  corpo / payoff
   ```

   Se for usar `ffmpeg -f concat` depois, gere `cortes.txt` com os trechos
   recortados na mesma ordem (um `file 'trechoNN.mp4'` por linha).
2. `legenda.ass` — paleta laranja da §4, revisada palavra por palavra contra a
   transcrição (nomes, números e gírias).
3. `mapa_hyperframes.md` — tabela da §5 (tempo, fala/evento, tipo, intensidade,
   duração, sincronia e justificativa) + lista das animações pontuais com
   justificativa.
4. `comandos.sh` — pipeline das etapas 0–5 acima, com os timestamps reais do EDL
   e do mapa já substituídos, pronto para rodar onde houver ffmpeg.

> Sem render, nunca escreva "vídeo final pronto": escreva "pacote de edição
> pronto para renderizar" e liste os 4 arquivos entregues (§11).

---

## Regras de ouro (TL;DR)

1. **Gancho em até 1,5 s:** sem saudação, sem logo — comece pelo resultado,
   conflito ou pergunta.
2. **Legenda laranja obrigatória:** `#FF8A00`, palavra-chave em `#FFB020`,
   contorno preto e dentro da safe area.
3. **Hyperframes são a assinatura do estilo:** punch-ins de 3–12% e cortes secos
   no beat/palavra; cadência média = 1 mudança a cada 0,8–2 s.
4. **Animação só com propósito:** número, revelação, contraste ou direcionar o
   olhar. Duração 150–600 ms e no máximo um elemento herói por quadro.
5. **Densidade e CTA único:** corte respiração/repetições, entregue a promessa e
   termine com uma ação específica.

> Regra de corte: se uma decisão não aumenta retenção ou clareza, corte.

### Árvore de decisão rápida

1. **É fala?** → legenda **laranja** obrigatória, sincronizada, 1–3 palavras por
   bloco.
2. **A frase é curta e tem peso** (gancho, número, revelação, contraste)? →
   aplique **hyperframe** (punch-in/corte no beat) e, se o ponto merecer
   destaque, **uma** animação de 150–600 ms.
3. **A frase é longa/densa ou a cena já tem movimento?** → sem animação; reduza
   o hyperframe e deixe a legenda laranja limpa fazer o trabalho.
4. **Não aumenta retenção nem clareza?** → corte.

---

## 1. Antes de editar — levante o brief

Se o usuário não informou, pergunte (ou assuma e declare o pressuposto):

| Item | O que definir | Padrão se omitido |
|---|---|---|
| Fonte | arquivo(s) de vídeo/áudio, duração bruta, qualidade | primeiro `.mp4`/`.mov` do diretório |
| Plataforma | TikTok / Reels / Shorts | Reels/Shorts (9:16) |
| Público | quem é o espectador alvo | curioso geral |
| Objetivo | entretenimento, ensino, venda, engajamento | retenção |
| Duração final | alvo em segundos | 30–45 s |
| Tom | calmo, energético, caótico, minimalista, "podcast" | energético e limpo |
| Identidade | cores, fonte, logo, handle | laranja `#FF8A00` como cor da marca |
| Legenda | cor principal e de destaque | **laranja** (fixo, ver §4) |
| Hyperframes | intensidade e frequência | médio, 1 troca a cada 0,8–2 s |

Sempre que usar uma suposição, cite-a no início da resposta para o usuário
conseguir corrigir.

**Checklist de ingest:** confirme fps, resolução, orientação, se o áudio tem
voz limpa e se há material suficiente para o gancho. Se a fonte for 16:9,
planeje o reframe vertical (§3) antes de cortar.

### 1.1 Perfil rápido por tipo de conteúdo

Escolha o perfil pelo material recebido e declare-o junto das suposições. A
assinatura (legenda laranja + hyperframes marcados + animação pontual) não muda;
muda só a dosagem.

| Tipo de conteúdo | Hyperframe | Animação | Legenda laranja |
|---|---|---|---|
| Talking-head / opinião | médio (A/B + punch-in 5–8%) | 0–5 pontuais (número, virada, CTA; ver exemplo em §5) | 1–3 palavras, karaokê opcional |
| Podcast / entrevista | médio (corte A/B a cada 1–2 s, sem zoom em toda frase) | 1 (revelação ou dado) | bloco curto, sem pop em toda palavra |
| Tutorial / ensino | leve a médio (punch-in só na etapa e no erro) | 1–3 (número da etapa, seta, reveal) | `#FFB020` no passo e no resultado |
| Notícia / dado / lista | médio (snap zoom + jump cut no número) | contagem rápida em 300–600 ms | destaque em cada item da lista |
| Venda / prova social | médio (antes/depois + punch-in no resultado) | 1–2 (prova, preço/CTA) | destaque na promessa e no CTA |
| Emocional / narrativa | leve (push-in lento, corte seco) | 0–1 (só no payoff) | sem karaokê, bloco mais longo |

---

## 2. Os 6 princípios da viralidade

1. **Gancho nos primeiros 1,5 s.** Nunca comece com "oi gente" ou logo. Comece
   com o resultado, a pergunta ou o conflito.
2. **Promessa explícita.** Até 3 s o espectador deve saber o que vai ganhar
   assistindo ("em 30 s você vai...").
3. **Curva de curiosidade.** A cada 5–8 s abra um "loop" (pergunta, dado
   incompleto, contraste) e feche um. Nunca feche todos de uma vez.
4. **Pattern interrupt a cada 2–3 s.** Corte, zoom, troca de plano, texto, som
   ou animação — algo muda na tela para resetar o cérebro. Use hyperframes para
   fazer isso com ritmo.
5. **Densidade informativa.** Remova respiração, "é", "né", pausas longas e
   repetições. Mantenha a fala natural, mas acelere o depurado (1,05–1,25x).
6. **Payoff + CTA no fim.** Entregue o prometido e termine com uma ação única e
   específica ("comenta 'MAPA'", "salva pra usar amanhã").

### Estrutura recomendada (30–45 s)

```
00:00–00:01.5  GANCHO        frase curta + gancho visual forte
00:01.5–00:03  PROMESSA      "você vai ver / aprender X"
00:03–00:06    CONTEXTO      mínimo necessário, já cortado
00:06–00:30    CORPO         3 blocos, cada um com loop + payoff parcial
00:30–00:38    PAYOFF         resultado, revelação ou transformação
00:38–00:42    CTA            uma ação só + texto na tela
```

### Primeiro frame e capa

O primeiro frame é a miniatura do feed e o teste mais barato de viralidade.

- **Rosto + texto curto:** sujeito visível, expressão legível e 3–6 palavras de
  texto laranja. Sem logo, sem preto, sem cartão de abertura.
- **Contraste imediato:** o frame precisa ser entendido em 0,3 s no tamanho de
  um selo. Se não dá para ler, aumente o texto ou simplifique.
- **Promessa visível:** o texto do primeiro frame deve ser a mesma promessa dos
  primeiros 1,5 s de fala. Não prometa no texto algo que o vídeo não entrega.
- **Teste A/B:** gere 2 primeiros frames (ex.: "resultado" vs. "erro") e troque
  só o primeiro segundo. É o teste de maior impacto por menor esforço — receita
  executável na §10.

### Banco de ganchos (adapte à fala real)

- **Resultado primeiro:** "Foi assim que eu [resultado] em [tempo]."
- **Erro:** "Você está fazendo [X] errado — e é por isso que [consequência]."
- **Contraste:** "Todo mundo faz [A]. O certo é [B]."
- **Segredo:** "Ninguém te contou isso sobre [tema]."
- **Pergunta:** "Por que [fenômeno estranho] acontece?"
- **Prova:** "Olha o antes e depois disso."
- **Urgência:** "Se você faz [X], para agora."
- **Lista:** "3 coisas que mudam [resultado] — a última é a mais forte."
- **Mito:** "Isso que você acredita sobre [tema] está errado."
- **In medias res:** comece no meio da ação mais interessante.

---

## 3. Workflow de edição (execute nesta ordem)

1. **Analise a fonte.** Duração, falas, silêncios, melhores momentos, erros.
   Use `ffprobe` e, se disponível, transcrição (Whisper) para marcar timestamps:

   ```bash
   ffprobe -v error -show_entries \
     format=duration:stream=index,codec_type,width,height,r_frame_rate \
     -of json in.mp4
   ```

2. **Escolha o gancho.** Priorize a frase mais surpreendente — mesmo que esteja
   no meio ou no final do material. Reordene sem medo.

3. **Monte o corte bruto (rough cut).** Apenas cortes e ordem. Sem efeitos.
   Valide a história antes de gastar tempo em acabamento. Registre o plano:

   | # | início | fim | o que acontece | por que entra | legenda / hyperframe |
   |---|---|---|---|---|---|
   | 1 | 00:00 | 00:01.5 | gancho | frase mais forte | punch-in + legenda laranja |

4. **Reframe para 9:16 (se a fonte não for vertical).** Enquadre o sujeito, não
   letterbox. Corte a lateral, não esprema a imagem. Veja §3.1.

5. **Ajuste o ritmo e aplique hyperframes/animações de imagem** (§5) — uma
   mudança por vez, só quando necessário. Marque tudo no mapa antes de renderizar.

6. **Escreva e revise a legenda laranja** (§4) — obrigatória (a maioria assiste
   sem som), mas **queime por último**, depois de todo movimento de câmera.

7. **Trate o áudio.** Voz inteligível, música abaixo da voz, sem clipes (§6).

8. **Queime a legenda e faça o mux final.** Texto fixo na safe area, nítido, com
   pop sincronizado no ASS.

9. **Exporte e valide.** Confira os primeiros 2 s e o final em tela real de
   celular (§7 e §8).

### 3.1 Reframe vertical (16:9 → 9:16)

- **Regra:** preencha a tela. Prefira **crop** acompanhando o rosto/sujeito a
  fundo desfocado com barras.
- **Sujeito:** mantenha olhos no terço superior (~35–40% da altura) e folga
  abaixo do queixo para a legenda.
- **Movimento:** se o sujeito se desloca, use keyframes de posição; não deixe o
  corte "pular" de enquadramento.
- **Dois sujeitos:** se não couberem, alterne planos A/B em vez de afastar.
- **Fundo desfocado:** use só quando o crop cortaria informação essencial; nesse
  caso, desfocado + sujeito nítido, nunca barras pretas.

```bash
# preencher 9:16 sem barras (funciona para 16:9, 4:3, 1:1 e vertical alto)
ffmpeg -i in.mp4 -vf \
  "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1" \
  -c:a copy vertical.mp4

# crop central clássico (fonte mais larga que 9:16; ajuste x/y para seguir o sujeito)
ffmpeg -i in.mp4 -vf \
  "crop='trunc(ih*9/16/2)*2':ih:'(iw-ow)/2':0,scale=1080:1920,setsar=1" \
  -c:a copy vertical.mp4
```

> Se o crop cortar a fala/ação, mantenha o plano original e use cortes A/B com
> close — não sacrifique a informação para caber no formato.

### 3.2 B-roll e pattern interrupt visual

B-roll não é enfeite: é o que impede o vídeo de virar "cabeça falando" por 40 s.
Use como pattern interrupt, não como colagem aleatória.

- **Quando cortar para B-roll:** substantivo abstrato ("processo", "resultado"),
  lista, transição de bloco, ou quando a fala descreve algo que o espectador
  precisa *ver*.
- **Quando NÃO cortar:** na frase mais forte do gancho, no payoff e em qualquer
  momento em que a expressão facial vende a emoção. Rosto > stock.
- **Duração:** 0,8–2,5 s por plano. B-roll curto demais pisca; longo demais
  esfria o ritmo.
- **Continuidade:** o B-roll entra e sai no mesmo ponto de ação (match cut) ou
  no beat. Evite transição chamativa entre rosto e B-roll: o corte seco basta.
- **Legenda por cima:** o B-roll continua embaixo da legenda laranja. Se o fundo
  for claro ou poluído, reforce o contorno preto ou use a caixa escura a ~70%.
- **Direção de olhar:** B-roll deve apontar para o que a fala acabou de dizer.
  Se não ilustra, corte.
- **Regra de 1:** no máximo um B-roll entre dois trechos de fala; não transforme
  o vídeo em montagem de banco de imagens.

---

## 4. Legendas laranjas (o maior fator de retenção)

**Regra fixa: toda legenda é laranja.** Se o fundo competir com o laranja,
primeiro reforce o contorno preto (4–5 px) ou use caixa escura a ~70% — mantendo
o texto laranja. Branco só entra como último recurso de legibilidade, avisando o
usuário e seguindo a escolha explícita dele (§ "Assinatura fixa"). A cor vira
identidade visual: o espectador reconhece o vídeo pelo laranja no feed.

### Paleta obrigatória

| Uso | Hex | ASS (`&HAABBGGRR`) | Quando |
|---|---|---|---|
| Legenda padrão | `#FF8A00` | `&H00008AFF` | 100% das falas |
| Palavra-chave / destaque | `#FFB020` | `&H0020B0FF` | termos que vendem a promessa |
| Contorno / caixa | `#0D0D0D` | `&H000D0D0D` | sempre, para separar do fundo |

### Regras de legenda

- **1–3 palavras por bloco** (até 7 em casos raros). Uma ideia por bloco e no
  máximo 2 linhas.
- **Duração:** 0,4–2,5 s por bloco. Nunca deixe legenda "congelada" enquanto a
  fala continua; nunca corra tanto que não dê para ler.
- **Palavra-chave:** laranja mais claro (`#FFB020`) e/ou 10–15% maior. Nunca
  troque para outra cor.
- **Fonte sem serifa e bold** (Montserrat, Inter, Anton). Mínimo ~48 px em
  1080x1920; o padrão confortável é 60–76 px.
- **Posição:** faixa inferior, acima da interface. Deixe ~10% livres no topo e
  ~15% na base. Máximo 2 linhas.
- **Contraste:** laranja com **contorno preto de 4–5 px** ou caixa preta a ~70%.
  Nada de sombra pesada. Fundo claro/laranja → use a caixa escura.
- **Sincronismo:** a palavra entra quando é falada; se houver música, alinhe a
  entrada ao beat.
- **Velocidade de leitura:** 12–20 caracteres por segundo. Se passar disso,
  divida em dois blocos — não diminua a fonte.
- **Quebra semântica:** quebre a linha onde a fala respira, nunca no meio de uma
  palavra, nome ou expressão.
- **Capitalização:** caixa alta em gancho, número e destaque (mais impacto
  laranja em miniatura); caixa baixa em frases explicativas longas (lê mais
  rápido). Nunca misture os dois estilos dentro do mesmo bloco.
- **Destaque com parcimônia:** no máximo 1 palavra-chave por bloco e 1 bloco
  destacado a cada 2–3. Se tudo é destaque, nada é.
- **Legenda automática não é entrega:** revise palavra por palavra (nomes,
  números, gírias e siglas). Erro de legenda destrói autoridade.
- **Não cubra:** boca, olhos, mãos e produto. Se cobrir, reposicione ou encurte
  o bloco — nunca sacrifique a leitura.
- **Sem pontuação visual poluída:** evite emoji, setas e caixas em toda legenda;
  isso é função da animação, não do texto.
- **Vídeo sem fala:** a "legenda" vira texto-chave (3–6 palavras) sincronizado
  à ação ou ao beat; não invente uma transcrição que não existe.
- **Prefira ASS/SRT** para edição e converta para bitmap somente se a plataforma
  não renderizar.

```bash
# extrair falas com Whisper (quando disponível)
whisper input.mp4 --model small --output_format srt --language pt
```

```ass
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920
WrapStyle: 0
ScaledBorderAndShadow: yes

[V4+ Styles]
Format: Name,Fontname,Fontsize,PrimaryColour,SecondaryColour,OutlineColour,BackColour,Bold,BorderStyle,Outline,Shadow,Alignment,MarginL,MarginR,MarginV,Encoding
Style: Default,Montserrat,64,&H00008AFF,&H00008AFF,&H000D0D0D,&H80000000,-1,1,5,0,2,60,60,420,1
Style: Hi,Montserrat,76,&H0020B0FF,&H0020B0FF,&H000D0D0D,&H80000000,-1,1,5,0,2,60,60,420,1
Style: Caixa,Montserrat,64,&H00008AFF,&H00008AFF,&H000D0D0D,&H4D0D0D0D,-1,3,0,0,2,60,60,420,1

[Events]
Format: Layer,Start,End,Style,Name,MarginL,MarginR,MarginV,Effect,Text
Dialogue: 0,0:00:00.20,0:00:01.10,Hi,,0,0,0,,{\fscx110\fscy110}NÃO FAÇA ISSO{\r}
Dialogue: 0,0:00:01.12,0:00:02.40,Default,,0,0,0,,Faça assim.
```

```bash
# queimar legenda ASS no vídeo (fonte na pasta ./fonts, se necessária)
ffmpeg -i cut.mp4 -vf "ass=legenda.ass:fontsdir=./fonts" \
  -c:v libx264 -crf 19 -preset medium -c:a copy out.mp4
```

> Memória ASS: a cor é `&HAABBGGRR` (alpha, azul, verde, vermelho). Para
> `#FF8A00` → `&H00008AFF`. Em `drawtext`/ffmpeg use `0xFF8A00` (RGB).
> `\r` volta ao estilo base; use `{\r}` no fim de um trecho com override.
> No alpha do ASS, `00` = opaco e `FF` = transparente: o estilo `Caixa`
> (`BorderStyle=3`, `BackColour=&H4D0D0D0D`) entrega a caixa preta a ~70%
> mantendo o texto laranja legível em fundos claros ou poluídos.

### 4.1 Zona segura (não cubra a interface)

```
1080 x 1920 (9:16)
┌────────────────────────┐  0 px
│   ~10% livres no topo  │  ← @usuário, status, busca
│                        │
│      área útil         │  ← rosto/sujeito e B-roll
│      ~1080 x 1420      │
│                        │
│   LEGENDA LARANJA      │  ← terço inferior, 1–2 linhas
│                        │
│   ~15% livres na base  │  ← CTA, nome da música, botões
└────────────────────────┘  1920 px
```

Regra prática: a legenda mora entre **62% e 80% da altura**. Abaixo de ~85% já
encosta na interface do Reels/TikTok; acima de ~55% começa a cobrir a boca.

### 4.2 Estilo karaokê laranja (destaque palavra a palavra)

O karaokê é o acabamento que mais "vende" legenda viral: a palavra acende em
laranja claro exatamente quando é falada. Use no bloco atual, nunca na tela
inteira.

- **Base:** laranja apagado `#B35F00` (`&H00005FB3`) para o texto ainda não falado.
- **Destaque:** laranja claro `#FFB020` (`&H0020B0FF`) para a palavra no ar.
- **Contorno preto fixo**, sem caixa (a não ser em fundo claro).
- **1–3 palavras por bloco**; o bloco termina quando a fala termina.

```ass
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920
WrapStyle: 0
ScaledBorderAndShadow: yes

[V4+ Styles]
Format: Name,Fontname,Fontsize,PrimaryColour,SecondaryColour,OutlineColour,BackColour,Bold,BorderStyle,Outline,Shadow,Alignment,MarginL,MarginR,MarginV,Encoding
Style: Karaoke,Montserrat,68,&H0020B0FF,&H00005FB3,&H000D0D0D,&H80000000,-1,1,5,0,2,60,60,420,1

[Events]
Format: Layer,Start,End,Style,Name,MarginL,MarginR,MarginV,Effect,Text
; \k = duração em centésimos de segundo (cs). A soma dos \k = duração do bloco.
Dialogue: 0,0:00:02.00,0:00:03.10,Karaoke,,0,0,0,,{\k25}ESSA {\k35}DICA {\k50}MUDA
```

- `\k` = troca seca · `\kf` = preenchimento em varredura · `\ko` = só contorno.
- Gere os tempos por palavra com Whisper/WhisperX (`--word_timestamps True`,
  saída JSON) e converta para `\k` (cs = segundos × 100).
- Sem timestamp por palavra? Estime proporcionalmente ao número de caracteres
  e revise na mão — nunca entregue karaokê dessincronizado.
- O karaokê **não substitui** o destaque de palavra-chave: em blocos com número
  ou promessa, use `#FFB020` + pop e deixe o karaokê desligado.

---

## 5. Animações e hyperframes — quando sim, quando não

**Regra de ouro:** animação é *ênfase*, não decoração. Hyperframe é *ritmo*, não
tremedeira. Se não aponta para algo importante ou não sustenta a atenção, é ruído.

### Hyperframes (estilo preferido)

Hyperframes são mudanças visuais rápidas e intencionais: cortes curtos,
punch-ins, alternância de ângulo/plano, zoom pop e re-enquadramento. Use para
dar energia, especialmente em vídeos falados, podcasts, tutoriais e hooks.

| Situação | Hyperframe indicado | Duração/frequência |
|---|---|---|
| Gancho / frase forte | punch-in 5–12% + corte seco | 200–500 ms |
| Fala contínua | alternar plano A/B ou zoom 100/106/100% | a cada 0,8–2 s |
| Palavra-chave | micro zoom/pop sincronizado à legenda laranja | 120–250 ms |
| Beat/música | corte no beat ou flash suave | no beat |
| Revelação | jump cut + zoom-out leve | 200–400 ms |
| Erro/mito | shake sutil ou corte brusco controlado | 150–300 ms |

### Intensidade do hyperframe (escolha antes de editar)

| Nível | Cadência | O que usar | Quando |
|---|---|---|---|
| Leve | 1 mudança a cada 2–3 s | corte seco + punch-in de 3–5% | ensino, emocional, dados densos |
| **Médio (padrão)** | 1 mudança a cada 0,8–2 s | punch-in 5–8%, alternância A/B, pop na palavra-chave | falas, podcast, tutoriais, hooks |
| Pesado | 1 mudança a cada 0,3–0,8 s | corte no beat + zoom 8–12% + flash curto | energia alta, montagem musical, meme |

Nunca ultrapasse o nível médio em frases longas: movimento demais destrói a
leitura da legenda laranja.

### Mapa de hyperframes (planeje antes de renderizar)

Hyperframe bom é hyperframe **marcado**. Antes de abrir o render, monte uma
tabela única com todos os movimentos do vídeo. Se você não consegue dizer por
que cada um existe, ele não entra.

| Tempo | Fala / evento | Tipo de hyperframe | Intensidade | Duração | Sincronizado com | Por quê |
|---|---|---|---|---|---|---|
| 00:00.0 | gancho | punch-in | 8% | 300 ms | 1ª palavra | prender no 1º frame |
| 00:04.2 | "o erro é..." | corte A/B | 6% | 400 ms | pausa removida | marcar a virada, cortar respiração |
| 00:09.8 | número | pop de escala | 10% | 250 ms | palavra-chave | dar peso ao dado |
| 00:18.5 | virada | jump cut | 0,3 s removidos | 1 frame | beat forte | mudar de bloco sem perder ritmo |
| 00:31.0 | CTA | push-in lento | 5% | 600 ms | entrada do texto | fechar com foco na ação única |

Regras do mapa:

- **Justificativa em uma frase.** Se não der para dizer o que o movimento
  acrescenta à retenção ou à clareza, ele não entra.
- **Um movimento por linha.** Nunca empilhe dois tipos no mesmo timestamp.
- **Cadência média:** 1 mudança a cada 0,8–2 s; em trecho denso, 1 a cada 2–3 s.
- **Abertura e fechamento:** o primeiro hyperframe vem junto com a 1ª palavra;
  o último acompanha o CTA, não o deixa órfão.
- **Continuidade:** punch-ins consecutivos devem variar (entra/sai, A/B, escala),
  senão o olho percebe o padrão e o efeito morre.
- **Ordem de render:** corte/reframe → hyperframe e animações de imagem →
  legenda laranja queimada por último (pop de texto no ASS). O texto fica fixo
  na safe area e nunca é escalado ou cortado por um punch-in.

**Regras de hyperframe:**
- **Corte com intenção.** Cada frame-change deve coincidir com palavra, beat,
  pausa removida ou mudança de ideia.
- **Movimento pequeno.** Prefira 3–12% de escala; acima disso parece amador.
- **Respire.** Em frases densas ou emocionais, reduza a frequência.
- **Evite enjoo.** Não empilhe shake + zoom + transição no mesmo momento.
- **Preserve continuidade.** Em falas, mantenha eixo e posição da cabeça
  estáveis.
- **Um herói por quadro.** Se a legenda é o herói, o resto fica parado.
- **Identidade laranja.** Em flash, pop de texto e brilho de CTA, use `#FFB020`
  em vez de branco puro — o efeito reforça a assinatura visual em vez de
  diluí-la.

### Orçamento de movimento (quanto é "necessário")

Estes números são **teto**, não meta. Movimento demais é o erro mais comum de
quem tenta "deixar viral".

| Janela | Hyperframes (nível médio) | Animações | Herói do quadro |
|---|---|---|---|
| 0–3 s (gancho) | 1–2 | no máximo 1 | legenda **ou** rosto |
| cada 10 s | 5–10 | 1–2 | 1 por quadro |
| 3 s finais (CTA) | 1 | no máximo 1 | CTA |

- **Cena já tem movimento?** Reduza o hyperframe; não some movimento a
  movimento.
- **Fala densa?** Troque animação por corte seco: menos estímulo, mais leitura.
- **Não sabe qual palavra/emoção a animação destaca?** É decoração → corte.

### Decisão em 3 perguntas (antes de animar)

1. **O que estou destacando?** Se não conseguir nomear em uma palavra, não
   anime.
2. **A informação já está clara sem o efeito?** Se sim, o efeito é decoração →
   corte.
3. **O quadro já tem movimento?** Então escolha **ou** hyperframe **ou**
   animação, nunca os dois.

Ordem de prioridade quando houver conflito: **legenda (leitura) > hyperframe
(ritmo) > animação (ênfase)**. Se a animação compete com a legenda laranja, a
animação perde.

**Exemplos de decisão (faça / não faça):**

| Fala / cena | Decisão | Por quê |
|---|---|---|
| "Em 30 segundos você dobra a retenção" | contagem `30` em 350 ms + `#FFB020`, sem zoom no vídeo | número é o herói; legenda laranja faz o resto |
| Frase densa de 8 s sobre um rosto parado | só corte seco / jump cut a cada 1–2 s, **sem animação** | animação competiria com a leitura |
| Cena de ação rápida com o mesmo dado | corte no beat e legenda laranja limpa, **sem efeito extra** | o quadro já se move |
| "Não faça isso" → "faça assim" | 1 shake de 200 ms no erro **ou** 1 wipe de 400 ms na revelação | um elemento herói por quadro, nunca os dois |
| "Salva e testa hoje" | pop de 400 ms no CTA + glow único | fecha com uma ação só, falada e escrita |

### Use animação quando...

| Situação | Animação indicada | Duração típica |
|---|---|---|
| Número, dado ou estatística | contagem / pop de escala | 300–600 ms |
| Palavra-chave da fala | pop + legenda laranja mais clara (`#FFB020`) | 150–250 ms |
| Revelação / "antes e depois" | wipe, slide ou reveal | 350–500 ms |
| Mudança de tema ou bloco | transição curta (fade/xfade) | 200–400 ms |
| Direcionar o olhar | seta, círculo ou sublinhado desenhado | 250–400 ms |
| Contraste ou erro comum | shake sutil + "X" ou "✓" | 200–300 ms |
| Gancho inicial | zoom-in rápido + texto entrando | 300–500 ms |
| Final/CTA | escala elástica + glow leve | 400–600 ms |

### NÃO anime/hyperframe quando...

- a frase é longa ou densa (o movimento atrapalha a leitura);
- já há movimento forte na cena (câmera tremida, ação rápida);
- mais de 1–2 efeitos acontecem ao mesmo tempo;
- o efeito custa mais atenção do que a informação que ele destaca;
- a legenda ainda está entrando (deixe a leitura terminar).

### Parâmetros de movimento

- **Entradas:** `ease-out` / leve overshoot (spring). Saídas: `ease-in` rápido.
- **Micro-animações:** 150–400 ms. Nada de transições de 1 s em vídeo curto.
- **Punch-in hyperframe:** 100% → 105–108% → 100% (até 112% só no gancho ou
  numa revelação), em 4–12 frames.
- **Sincronismo:** case a animação com o beat da música ou com o corte.
- **Intensidade:** no máximo um elemento herói animado por quadro.
- **Segurança:** mantenha texto e gráficos dentro da safe area (9:16 →
  ~1080x1420 úteis, centralizados).

### Biblioteca de hyperframes (escolha um, sempre)

| Nome | Como fazer | Quando | Duração |
|---|---|---|---|
| **Punch-in** | zoom 105–108% e volta | gancho, palavra-chave | 4–8 frames |
| **Snap zoom** | corte seco para 110–112% | revelação, número | instantâneo |
| **Jump cut** | remover 0,2–0,5 s de pausa e emendar | fala contínua | 1 frame |
| **A/B** | alternar plano aberto/fechado | podcast, tutorial | 0,8–2 s |
| **Push-in lento** | 100% → 105% | CTA, emoção | 600–1000 ms |
| **Flash frame** | 1–2 frames claros, preferencialmente `#FFB020` em baixa opacidade (mantém a identidade laranja) | beat forte | 1–2 frames |
| **Shake** | deslocamento 3–5 px | erro, mito, contraste | 150–250 ms |
| **Whip pan fake** | slide + blur direcional | troca de bloco | 4–8 frames |
| **Speed ramp** | 1,05–1,25x na fala densa | ritmo | trecho inteiro |
| **Pop de texto** | 90% → 110% → 100% | palavra-chave, CTA | 250–400 ms |

Regras da biblioteca:

- **Um por vez.** Nunca combine punch-in + shake + flash na mesma janela.
- **Varie.** Punch-ins consecutivos iguais viram padrão previsível; alterne com
  corte seco e A/B.
- **O corte seco é o hyperframe mais barato e mais eficaz.** Na dúvida, corte.
- **Sem blur exagerado.** Whip pan fake é 4–8 frames; acima de 10 vira borrão.

### Sincronia legenda laranja ↔ hyperframe

O par que define o estilo: a palavra-chave entra em `#FFB020` **no mesmo frame**
em que o punch-in começa.

- O punch-in dura o tempo da palavra (150–250 ms); a legenda continua legível
  depois que o movimento termina.
- A palavra-chave ganha no máximo 10–15% de escala; o vídeo inteiro, 3–12%.
- Se a legenda é o herói do quadro, o fundo fica parado.
- Não sincronize hyperframe em toda palavra: só nas que carregam a promessa
  (gancho, número, revelação, CTA).
- Se o corte já tem movimento forte, deixe só o pop da legenda — os dois juntos
  competem e o olho perde o texto.

```ass
; pop da palavra-chave: 100% -> 112% -> 100% em 320 ms
Dialogue: 0,0:00:02.00,0:00:03.20,Hi,,0,0,0,,{\fscx100\fscy100\t(0,160,\fscx112\fscy112)\t(160,320,\fscx100\fscy100)}PALAVRA-CHAVE
```

### Exemplo completo de 35 s (referência de calibragem)

Use como gabarito de dosagem para um talking-head de opinião: **1 mudança a
cada 1–2 s**, **5 animações pontuais** e **legenda laranja fixa por cima** de
todo o movimento. A fala é ilustrativa — na edição real, cada linha vem da
transcrição revisada (§2 e §4).

| Tempo | Bloco / fala | Legenda laranja (`#FF8A00` / `#FFB020`) | Hyperframe | Animação / som |
|---|---|---|---|---|
| 0.0–1.5 | gancho: "Você está editando errado" | `VOCÊ ERROU` (`Hi`) | punch-in 8% em 0.0 (1ª palavra) + corte seco 0.9 | whoosh 100 ms; sem animação |
| 1.5–3.0 | promessa: "em 30 s dobra a retenção" | `EM 30 S` · `DOBRA RETENÇÃO` | corte A/B em 1.5 | contagem `30` em 350 ms (número) |
| 3.0–8.0 | erro 1: começo com silêncio | `SILÊNCIO` · `MATA O GANCHO` | jump cut 4.2 (0,3 s removidos) + A/B 6.2 | nenhuma (fala densa) |
| 8.0–14.0 | erro 2: primeiro frame fraco | `PRIMEIRO FRAME` · `DECIDE` | punch-in 6% em 8.0 + snap zoom 11.3 | seta desenhada 300 ms (direção de olhar) |
| 14.0–21.0 | acerto: legenda laranja e hyperframe | `LEGENDAS` · `LARANJA` · `UM POR VEZ` | A/B 15.2 · corte/pop 16.9 · jump cut 18.7 | pop `#FFB020` em `LARANJA` em 16.9, no mesmo frame do corte |
| 21.0–28.0 | demonstração no corte real | `CORTE NO BEAT` · `SEM EXAGERO` | corte seco 21.0 · punch-in 7% 24.4 · jump cut 26.2 | nenhuma (cena já se move) |
| 28.0–32.0 | payoff: antes e depois | `ANTES` · `DEPOIS` | jump cut 28.0 + zoom-out leve 30.2 | wipe reveal 400 ms |
| 32.0–35.0 | CTA: "salva e testa hoje" | `SALVA E TESTA` | push-in 5% em 32.0 | pop 400 ms + 1 glow; CTA falado = escrito |

> Conferência do exemplo: 16 mudanças visuais em 35 s (média ~1 a cada 2 s),
> 5 animações pontuais (número, direção de olhar, palavra-chave, revelação e CTA),
> nenhum frame com dois efeitos, e a legenda laranja queimada **depois** do
> movimento, sempre na faixa de 62–80% da altura.

### Receitas (ffmpeg)

> Ajuste `d`, `st` e expressões aos timestamps reais do seu corte.

```bash
# Zoom-in progressivo (Ken Burns) — bom para gancho e fotos
# d=1 preserva o ritmo original; on = frame de saída (150 frames ≈ 5 s a 30 fps).
ffmpeg -i in.mp4 -vf \
"scale=2160:3840,zoompan=z='min(1+on*0.00167,1.25)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30" \
-t 5 out.mp4

# Hyperframe punch-in (zoom rápido e volta) — bom para palavra-chave/hook
# ot = timestamp de saída em segundos; punch-in entre 1.00 s e 1.20 s.
ffmpeg -i in.mp4 -vf \
"scale=2160:3840,zoompan=z='if(between(ot,1.0,1.2),1+0.08*sin(PI*(ot-1.0)/0.2),1)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30" \
-c:a copy out.mp4

# Hyperframe alternado A/B (plano aberto/fechado) por ciclos
# Ciclo de 2 s: 0–1 s normal, 1–2 s punch-in leve.
ffmpeg -i in.mp4 -vf \
"scale=2160:3840,zoompan=z='if(lt(mod(ot,2),1),1,1.06)':x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':d=1:s=1080x1920:fps=30" \
-c:a copy out.mp4

# Fade de entrada/saída
ffmpeg -i in.mp4 -vf \
"fade=t=in:st=0:d=0.35,fade=t=out:st=8.65:d=0.35" out.mp4

# Transição entre dois clipes (same size/fps)
ffmpeg -i a.mp4 -i b.mp4 -filter_complex \
"[0:v][1:v]xfade=transition=fade:duration=0.35:offset=4.65[v]" \
-map "[v]" out.mp4

# Texto cinético com fade + subida (pop suave via alpha e posição)
ffmpeg -i in.mp4 -vf \
"drawtext=fontfile=/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf:text='VIRAL':fontsize=96:fontcolor=0xFF8A00:x='(w-text_w)/2':y='h*0.62-(t-1)*120':alpha='if(lt(t,1),0,if(lt(t,1.3),(t-1)/0.3,if(gt(t,2.2),max(0,1-(t-2.2)/0.3),1)))':enable='between(t,1,2.5)'" \
out.mp4

# Contador de 0 a 100 em 1 s (o enable limita a contagem; (t-3) zera no início)
ffmpeg -i in.mp4 -vf \
"drawtext=fontfile=/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf:text='%{eif\\:min(100\\,(t-3)*100)\\:d}':fontsize=110:fontcolor=0xFFB020:x='(w-text_w)/2':y='(h-text_h)/2':enable='between(t,3,4)'" \
out.mp4

# Shake sutil (erro/contraste) — use com moderação
ffmpeg -i in.mp4 -vf \
"crop=1040:1840:x='(in_w-out_w)/2+4*sin(2*PI*t*18)':y='(in_h-out_h)/2+3*cos(2*PI*t*18)',scale=1080:1920" out.mp4
```

> Memória `zoompan`: use `ot` (timestamp de saída, em segundos) ou `on`
> (número do frame de saída) para sincronizar cortes e punch-ins — `t` é o
> timestamp de **entrada** e não acompanha bem quadros repetidos. Mantenha
> `d=1`; valores maiores repetem cada frame de entrada e transformam o clipe em
> câmera lenta. `drawtext` e `crop`, sim, aceitam `t`.

Para animações mais ricas (escala elástica de texto, máscaras, sublinhado
desenhado), renderize o elemento em PNG com fundo transparente e anime com
`zoompan`/`overlay`, ou use ASS com tags `\fscx`, `\fscy`, `\move`, `\t` e
`\clip`.

### Receita de anúncio/CTA no fim

1. Último frame do payoff fica 0,3 s parado.
2. Texto do CTA entra com `\fscx90\fscy90` → `\fscx110\fscy110` → `\fscx100`
   em 400 ms.
3. Um único brilho/glow leve, uma vez. Sem loop.
4. CTA escrito na tela **e** falado; mesma palavra nos dois.

### 5.1 Mesma regra no CapCut / Premiere / Resolve

Sem ffmpeg, a assinatura continua idêntica — só mude a ferramenta:

| Elemento | Configuração |
|---|---|
| Legenda laranja | `#FF8A00`, destaque `#FFB020`, contorno preto 4–5 px, bold sem serifa, 60–76 px em 1080x1920, faixa de 62–80% da altura |
| Hyperframe (punch-in) | keyframe de escala 100 → 105–108% → 100% em 4–12 frames; ease-out na entrada, corte seco na saída; alterne com corte A/B |
| Animação | 150–600 ms, ease-out, 1 elemento herói por quadro, só em número, revelação, contraste, direção de olhar ou CTA |
| Ordem das camadas | clipe com movimento embaixo → **camada de texto fixa por cima** (não herde o zoom do clipe) |
| Áudio / export | voz −14 LUFS, música 12–20 dB abaixo, H.264/yuv420p + AAC 48 kHz |

---

## 6. Áudio

- **Voz:** `loudnorm` alvo **I=-14 LUFS, TP=-1.5 dB, LRA=11** (padrão redes).
- **Música:** 12–20 dB abaixo da voz; use `sidechaincompress` (ducking) se a
  voz for sobreposta à música.
- **Licença:** use faixa royalty-free/licenciada; não embuta música protegida em
  conteúdo comercial. Se o usuário fornecer a faixa, assuma que ele tem os
  direitos e não troque sem avisar.
- **Sem clipes:** detecte com `silencedetect` e remova.
- **Efeitos:** whoosh na transição, "pop" no texto, tick no contador — um por
  evento. **Som do hyperframe:** whoosh curto (80–150 ms) antes do corte, pop
  (30–60 ms) no texto, a −18/−24 dB, nunca acima da voz. Se o efeito for
  genérico, prefira corte seco sem som.
- **Beat:** se houver música, marque o BPM e alinhe cortes/hyperframes aos
  batimentos fortes. Não corte em todo beat: só nos que sustentam a fala.

```bash
# medir loudness (two-pass)
ffmpeg -i in.mp4 -af "loudnorm=I=-14:TP=-1.5:LRA=11:print_format=json" -f null -

# aplicar com valores medidos (substitua os measured_*; não reencode o vídeo)
ffmpeg -i in.mp4 -af "loudnorm=I=-14:TP=-1.5:LRA=11:measured_I=-22.1:measured_TP=-3.2:measured_LRA=8.0:measured_thresh=-32.4:offset=-0.5:linear=true" \
-c:v copy -c:a aac -b:a 192k out.mp4

# ducking da música pela voz (música ~15 dB abaixo; asplit evita usar a voz 2x)
ffmpeg -i voice.wav -i music.mp3 -filter_complex \
"[0:a]asplit=2[voice][sc];[1:a]volume=-15dB[music];[music][sc]sidechaincompress=threshold=0.03:ratio=8:attack=15:release=300[duck];[voice][duck]amix=inputs=2:duration=first:dropout_transition=0:normalize=0[a]" \
-map "[a]" -c:a aac -b:a 192k mix.m4a

# mux do mix com o vídeo, sem reencodar a imagem
ffmpeg -i edit.mp4 -i mix.m4a -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest out.mp4

# detectar silêncios
ffmpeg -i in.mp4 -af "silencedetect=noise=-35dB:d=0.4" -f null - 2> silencios.txt
```

---

## 7. Presets de exportação

| Plataforma | Resolução | FPS | Duração ideal | Observações |
|---|---|---|---|---|
| Reels / Shorts / TikTok | 1080x1920 | 30 (ou 60) | 15–60 s | safe area 10% topo / 15% base |
| TikTok (qualidade) | 1080x1920 | 30 | 21–34 s | upload direto, sem marca d'água |
| YouTube longo | 1920x1080 | 30 | 8 min+ | capítulos + thumbnail |
| YouTube Shorts | 1080x1920 | 30 | < 60 s | `#shorts` no título |

```bash
# H.264 / AAC, bom para redes sociais
ffmpeg -i edit.mp4 \
-c:v libx264 -preset medium -crf 20 -pix_fmt yuv420p \
-profile:v high -level 4.2 -movflags +faststart \
-c:a aac -b:a 192k -ar 48000 -ac 2 out.mp4
```

Sempre use `-pix_fmt yuv420p` e `-movflags +faststart` para compatibilidade.
Se a plataforma reclamar de áudio, normalize para `-ar 48000 -ac 2`.

---

## 8. Checklist final (antes de entregar)

- [ ] Gancho surge em ≤ 1,5 s e não é logo/saudação.
- [ ] Promessa clara até 3 s.
- [ ] Pelo menos um pattern interrupt a cada 2–3 s.
- [ ] Mapa de hyperframes fechado: cada movimento tem timestamp, tipo,
      intensidade e justificativa.
- [ ] Hyperframes usados com intenção: cortes/punch-ins sincronizados, sem
      tremor excessivo.
- [ ] Nos destaques, o pop da legenda laranja e o punch-in começam no mesmo
      frame.
- [ ] B-roll ilustra a fala, dura 0,8–2,5 s e não cobre a legenda laranja.
- [ ] Sem silêncios > 0,5 s (salvo intenção dramática).
- [ ] Legendas **laranjas** (`#FF8A00`), palavras-chave em laranja claro
      (`#FFB020`), contorno preto e dentro da safe area.
- [ ] Legenda queimada **depois** dos hyperframes: fica fixa e nítida, sem
      escalar ou ser cortada por punch-in.
- [ ] Nenhuma legenda com mais de 2 linhas ou tempo ilegível.
- [ ] Nenhum bloco de legenda acima de ~20 caracteres/s e quebras semânticas
      corretas.
- [ ] Se houver karaokê: a palavra acende no frame falado e a soma dos `\k`
      fecha a duração do bloco (sem sobra nem atraso).
- [ ] O primeiro frame já comunica o tema (sem logo, sem preto, sem "oi").
- [ ] Hyperframes não cobrem boca/olhos nem cortam a palavra em destaque.
- [ ] Áudio em ~-14 LUFS, música abaixo da voz, sem clipes nem clipping.
- [ ] Animações têm propósito, duração curta e não competem entre si.
- [ ] Enquadramento vertical preenche a tela (sem barras pretas).
- [ ] Payoff entrega o que a promessa anunciou.
- [ ] CTA único e específico, escrito e falado.
- [ ] **Teste do mudo:** dá para entender a história e a promessa só pela
      legenda laranja?
- [ ] **Teste de 0,3 s:** o primeiro frame é legível em tamanho de miniatura?
- [ ] **Teste de 10 s:** em qualquer ponto do vídeo, algo muda na tela?
- [ ] **Orçamento de movimento** (§5) respeitado: nenhum efeito compete com a
      legenda no mesmo frame.
- [ ] Exportado em H.264/yuv420p, testado no celular em tela cheia:

      ```bash
      ffprobe -v error -show_entries format=duration,size:stream=codec_name,pix_fmt,width,height \
        -of default=nw=1 out.mp4
      ```

---

## 9. Erros comuns a evitar

- Abrir com introdução longa ou logos → perde o gancho.
- Legenda pequena, fina, branca ou com sombra pesada → perde a identidade e a
  leitura no celular. Laranja sem contorno também some em fundos claros.
- Legendas grandes demais cobrindo o rosto ou a ação.
- Música alta demais → voz ininteligível.
- Efeitos grátis em excesso → parecer amador e cansar.
- Hyperframe sem ritmo (zoom/corte aleatório) → causa enjoo e parece amador.
- Usar 3 animações ao mesmo tempo → nenhuma é vista.
- Cortar a resposta antes do payoff → frustra e mata a retenção.
- Vários CTAs → nenhuma ação.
- Letterbox ou imagem espremida no 9:16 → desperdiça tela e retenção.
- Exportar sem `faststart` ou com pixel format incompatível → falha no upload.

---

## 10. Métricas de referência (para iterar)

Use como metas heurísticas, não como verdades absolutas:

| Métrica | Meta saudável | Se estiver abaixo |
|---|---|---|
| Retenção em 3 s | > 70% | troque o gancho; corte a primeira frase |
| Tempo médio assistido | > 50% da duração | acelere o meio, remova blocos |
| Retenção no fim | > 25–35% | encurte o vídeo ou melhore o payoff |
| Salvamentos + compartilhamentos | crescimento constante | falta utilidade/emoção ou CTA fraco |

Sempre entregue **2 ganchos alternativos** e **2 primeiros frames/capas** para
teste A/B. Mudar só o primeiro segundo (ou só a capa) costuma ser o teste de
maior impacto por menor custo de produção.

### Como gerar as variantes A/B (sem refazer o vídeo)

1. **2 capas / primeiros frames:** extraia o frame de abertura de cada gancho e
   troque só o texto de 3–6 palavras em laranja (ex.: "resultado" vs. "erro"):

   ```bash
   ffmpeg -ss 0.2 -i final.mp4 -frames:v 1 -q:v 2 capa_A.jpg
   ffmpeg -ss 0.2 -i hook_B.mp4 -frames:v 1 -q:v 2 capa_B.jpg
   ```

2. **2 ganchos alternativos:** reordene só os primeiros 0–1,5 s com outra frase
   forte do material (resultado, erro ou pergunta), mantendo a **mesma promessa**
   e o **mesmo corpo**. Se a troca mudar a fala, gere `legenda_B.ass` e queime
   sobre o mesmo `motion.mp4` com o comando da etapa 4 do pipeline — o resto do
   vídeo não precisa ser renderizado de novo.
3. **Decisão:** publique A e B com o mesmo corpo e compare a retenção em 3 s;
   mantenha o vencedor e teste a próxima variante.

---

## 11. Formato da resposta ao usuário

Ao finalizar, entregue:

1. **Resumo criativo**: gancho, promessa e payoff escolhidos.
2. **Arquivo final**: caminho do vídeo exportado.
3. **Decisões de edição**: cortes principais, ritmo, hyperframes e animações
   aplicadas (e por quê) e confirmação de que as legendas estão em laranja.
4. **Versões para teste A/B**: 2 ganchos alternativos e 2 primeiros
   frames/capas (arquivos ou sugestões, conforme §10).
5. **Métricas a acompanhar**: retenção em 3 s, % assistido até o fim,
   compartilhamentos e salvamentos.

> **Sem `ffmpeg` no ambiente:** troque o item 2 por **pacote de edição** (EDL
> com timestamps, `legenda.ass`, mapa de hyperframes/animações e comandos de
> render) e diga explicitamente que o vídeo ainda não foi renderizado.

---

## 12. Prompts prontos (copie e adapte)

Use estes comandos para acionar a skill sem escrever o brief inteiro.

**Edição completa:**

```
Edite [arquivo] para Reels/Shorts 9:16, 30–45 s, seguindo a skill editor-viral:
gancho em até 1,5 s, promessa até 3 s, legendas laranjas #FF8A00 (destaque
#FFB020), hyperframes no nível médio sincronizados à fala/beat e animações
curtas só em números, revelações e CTA. Remova silêncios e repetições,
normalize a voz e entregue o mp4 final + 2 ganchos alternativos.
```

**Só legenda:**

```
Gere a legenda ASS da skill editor-viral para [arquivo]: laranja #FF8A00,
palavra-chave em #FFB020, Montserrat bold, contorno preto 5 px, 1–3 palavras
por bloco, 12–20 caracteres/s, dentro da safe area de 1080x1920. Revise nomes
e números e queime no vídeo.
```

**Só karaokê laranja:**

```
Gere a legenda ASS karaokê da skill editor-viral para [arquivo], com word-level
timestamps: base laranja apagado #B35F00, palavra falada em #FFB020, contorno
preto 5 px, Montserrat bold, 1–3 palavras por bloco, na zona segura de
1080x1920. Revise nomes e números e queime no vídeo.
```

**Só hyperframes:**

```
Aplique hyperframes nível médio no corte [arquivo], seguindo editor-viral:
punch-in de 5–8% e cortes secos a cada 0,8–2 s, sempre na palavra ou no beat.
Não mexa na legenda laranja e não empilhe efeitos. Entregue o plano de cortes
com timestamps antes de renderizar.
```

**Só animações:**

```
Marque e aplique animações de 150–600 ms nos pontos de número, revelação,
contraste e CTA de [arquivo], seguindo editor-viral. Um elemento herói por
quadro, ease-out na entrada, sem competir com a legenda. Liste cada animação
com timestamp e justificativa.
```

---

## 13. Glossário rápido

| Termo | Significado |
|---|---|
| **Gancho** | Primeiros 1,5 s que decidem se o espectador fica. |
| **Loop aberto** | Pergunta ou informação incompleta que prende a atenção. |
| **Pattern interrupt** | Mudança visual/sonora que "reseta" o cérebro. |
| **Hyperframe** | Corte/micro-movimento rápido (punch-in, A/B, zoom pop) para dar ritmo. |
| **Punch-in** | Zoom súbito de 3–12% que aproxima o sujeito. |
| **Safe area** | Zona visível sem a interface da plataforma (~10% topo, ~15% base). |
| **Payoff** | Entrega do que a promessa do início anunciou. |
| **CTA** | Chamada única para uma ação específica. |
