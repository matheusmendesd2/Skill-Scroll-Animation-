---
name: "apresentacao-scroll-animada"
description: "Monta apresentações animadas em que o scroll do mouse avança a história (Remotion + 3D + personagem com o rosto real), com tema narrativo, multiagentes, revisão frame a frame e canvas."
---

# Apresentação animada guiada por scroll

Receita para fazer apresentações no estilo "Mendão a Bordo": uma história contínua em que **a posição do scroll É a linha do tempo** de uma composição Remotion. A pessoa rola o mouse (ou usa ← → / passador de slides) e as cenas avançam com transições cinematográficas, elementos 3D, um personagem com o rosto real do apresentador, fotos e vídeos dela.

Serve para qualquer assunto: apresentação pessoal para um time novo, onboarding, lançamento de produto, retrospectiva de projeto, história de uma área. O que muda é o **tema narrativo** (aviação/hangar, espaço, trem, navio, laboratório, estádio…), o conteúdo e as mídias.

## 1. Briefing (antes de construir)

Leia tudo o que a pessoa mandou (texto, fotos, vídeos, prints). Pergunte só o que mudaria o resultado, numa única rodada (AskUserQuestion, até 4 perguntas), por exemplo:
- Tema/metáfora visual (se não foi dito): sugira 2–3 ligados ao assunto ou ao nome da área.
- Público e tela (projetor? notebook?) — define tamanho de texto.
- Dúvidas de conteúdo ambíguas (palavras que parecem erro de digitação, nomes de pessoas nas fotos).

Regras de conteúdo: não invente fatos, números ou nomes. Fatos extras que você deduzir das mídias (ex.: vídeo de doação de sangue ao lado do tipo sanguíneo) entram só se confirmados — liste-os nas perguntas do final.

## 2. Estrutura narrativa

- Divida em **seções** (5–8), cada uma um "lugar" da metáfora (ex.: hangar → check-in → cockpit → motor → cabine → porão → horas de voo → decolagem). Cada seção tem uma transição própria que faz sentido no tema (voar pelas nuvens, faixa de manutenção, íris de janela, porta de carga).
- Dentro de cada seção, **beats**: momentos em que um bloco de informação está completo e parado ≥ 0,6 s para a pessoa falar. Os beats são os pontos onde ← → / passador param.
- Duração típica: 150–200 s de linha do tempo, 60 fps, 1920×1080, ~150 px de scroll por segundo.
- Escreva todo o texto da tela (pt-BR) literalmente no brief, por seção e beat, com tempos locais.

## 3. Direção de arte

Defina um sistema pequeno e ousado, específico do tema (não genérico):
- Paleta: fundo escuro temático + 2 acentos (um quente, um frio) + cores semânticas só para alertas/checklists.
- Tipografia: 1 display com personalidade (ex.: Big Shoulders Display), 1 sans de corpo, 1 mono para rótulos/dados. Use @fontsource (importar `@fontsource/<fam>/latin-700` **sem** `.css` — o exports do pacote já acrescenta).
- Primitivos compartilhados (Kicker, Title, Body, Panel com faixa de cabeçalho, Tag, NameTag, Photo, VideoLoop, MediaFrame com formas do tema).
- Proibido: emoji, gradientes "lavados", cards com borda colorida à esquerda, ícones genéricos. Ícones = SVG de traço.
- Linguagem de movimento: entradas 0,5–0,9 s ease-out, saídas 0,35–0,6 s ease-in, staggers 0,1–0,25 s, câmera 1,2–3 s ease-in-out; tudo entra E sai com movimento.
- Texto ≥ 26 px, margens ≥ 80 px, contraste ≥ 4,5:1.

## 4. Stack técnico

Vite + React 19 + `remotion` + `@remotion/player` + `@remotion/three` + three + @react-three/fiber, `vite-plugin-singlefile`. Siga a skill oficial do Remotion (repo `remotion-dev/skills`, pasta `skills/remotion-markup`): tudo dirigido por `useCurrentFrame()` + `interpolate` com clamp; `useCurrentFrame` nos menores componentes; propriedades CSS `translate/scale/rotate`; 3D via `<ThreeCanvas>`.

Exceção importante (apresentação ao vivo): loops "de GIF" e vida ambiente (nuvens, luzes piscando, perna balançando) usam **CSS @keyframes em tempo real**, porque quando a pessoa para de rolar o frame congela. Vídeos usam `<video autoplay muted loop playsInline>` comum (não `<Video>` do Remotion), só MP4 H.264 + poster.

Estrutura de pastas:
```
src/config.ts        FPS, WIDTH, HEIGHT, s(seg)
src/timeline.ts      SECTIONS, BEATS, TRANSITIONS, PRE/POST
src/theme.ts         tokens
src/lib/anim.ts      prog/ps/win/rise/slideIn/pop/springAt/countUp/rand
src/lib/section.tsx  useSectionFrame(), isQA(), SectionBoundary
src/ui/              primitivos compartilhados
src/Presentation.tsx raiz: Stage3D → seções (Sequence) → Transitions → GlobalFX (grão+vinheta)
src/scroll/ScrollPresentation.tsx  Player + scroll
src/preview.tsx + preview.html     preview isolado por módulo (?mod=scenes/S2X&qa=1)
src/character/  src/stage3d/  src/scenes/  src/transitions/
scripts/shot.mjs  scripts/package.mjs
public/media/  public/avatar/
```

### Linha do tempo e seções
```ts
// timeline.ts
export const SECTIONS = [{id:'S0', name:'Abertura', start:0, end:9}, /* … contíguas */];
export const BEATS = [{t:0,label:'Início'}, {t:8,label:'Bem-vindo'}, /* … */];
export const TRANSITIONS = [{at:34, kind:'clouds', half:1.2}, /* … */];
export const PRE = s(1), POST = s(1); // seções montadas 1 s antes/depois
// lib/section.tsx
export const useSectionFrame = () => useCurrentFrame() - PRE; // 0 = início nominal
```
Em `Presentation.tsx`, cada seção vai num `<Sequence from={start-PRE} durationInFrames={dur+PRE+POST}>` e passa por um **Gate**: cenas opacas (fundo cheio) só renderizam dentro do intervalo nominal; overlays transparentes podem usar pre/post-roll. Sem isso, uma cena opaca tapa o 3D ou a cena anterior enquanto a transição ainda está semitransparente. Envolva cada seção num error boundary que desenha uma caixa vermelha (uma cena quebrada não derruba as outras).

### Player guiado por scroll (núcleo)
```tsx
const PX_PER_SECOND = 150;
const SMOOTH = matchMedia('(prefers-reduced-motion: reduce)').matches ? 1 : 0.14;
// trilho de scroll: <div style={{height:`calc(${TOTAL_SECONDS*PX_PER_SECOND}px + 100vh)`}}/>
// Player fixo em tela cheia: controls/autoPlay/clickToPlay/spaceKeyToPlayOrPause = false
useEffect(() => {
  const onScroll = () => { const max = document.documentElement.scrollHeight - innerHeight;
    target.current = (scrollY / max) * (DURATION - 1); };
  let raf = 0; const tick = () => {
    const d = target.current - current.current;
    current.current = Math.abs(d) < 0.35 ? target.current : current.current + d * SMOOTH;
    const f = Math.round(current.current);
    if (f !== last.current) { last.current = f; playerRef.current?.seekTo(f); setFrame(f); }
    raf = requestAnimationFrame(tick); };
  addEventListener('scroll', onScroll, {passive:true}); raf = requestAnimationFrame(tick);
  return () => { removeEventListener('scroll', onScroll); cancelAnimationFrame(raf); };
}, []);
// Teclado: ↓ → PageDown Espaço Enter = próximo beat; ↑ ← PageUp = anterior; Home/End; F = tela cheia.
// "glideTo(frame)": anima window.scrollTo com ease-in-out (550–2200 ms).
```
HUD fora da composição: barra segmentada por seção (botões clicáveis), nome da seção + beat atual, botão de tela cheia, some após 2,6 s parado; dica "Role para…" só no frame 0; pré-carregamento das fotos não bloqueante (linha fina no topo). O frame 0 precisa ser uma imagem bonita e legível (é a miniatura e a primeira impressão).

## 5. Personagem com o rosto real

1. Escolha a foto mais frontal, sorrindo, bem iluminada, fundo contrastante. Recorte a região da cabeça (Haar cascade do OpenCV baixado do GitHub, ou coordenadas manuais olhando a imagem com grade).
2. Remova o fundo com `rembg` modelo `u2net_human_seg` (o `birefnet-portrait` dá OOM com ~7 GB de RAM). Aplique uma máscara poligonal à mão para isolar só a cabeça (tirar outras pessoas, parede, gola), remova pixels de parede (baixa saturação + claros), erode 1 px + feather 0,7–0,9 px, endireite a cabeça (rotação pelo ângulo dos olhos), upscale 2× Lanczos + unsharp leve.
3. Gere `face.json` com `w,h,chin,top,hairline,eyeY,faceL,faceR,neckW,skin,skinShadow` (pele amostrada da bochecha).
4. Corpo vetorial chibi (cabeça ≈ 40 % da altura) com o figurino do tema, contorno de tinta consistente, juntas arredondadas. Rig em SVG com interface estável: `Pilot`/`Personagem` com `pose`, `x,y` (pés), `height`, `seated`, acessórios 0..1 (chapéu, fone), objeto na mão, `flip` (nunca espelhar a foto); `POSES`, `walkPose(phase)` com `WALK_STRIDE` (mover a âncora `phase*STRIDE*height/560` para os pés não deslizarem), `waveCycle`, `workCycle`, `breatheCycle`, `mixPose`, `pilotPoints()` (cabeça, mão, assento).
5. Faça uma **folha de personagem** (poses + loops) e mostre para a pessoa aprovar cedo.

## 6. Mídias
- Fotos: recorte toda a UI de celular/Instagram, figurinhas, menções, datas e margens; JPEG q86 progressivo, lado maior ≤ 1200 px (fotos de 1600 px deram falha de decodificação em colagens grandes), nunca esticar (object-fit cover + object-position).
- Vídeos: MP4 H.264 yuv420p 30 fps CRF 27 `-preset veryfast` `+faststart` `-an`, 5–9 s do melhor trecho, recortando legendas/figurinhas; poster = primeiro frame. WebM não é necessário.
- Mapeie quem é quem nas fotos; peça confirmação se houver dúvida.
- Não use mídias que exponham a pessoa de forma inadequada para o contexto (ex.: sem camisa numa apresentação de trabalho).

## 7. 3D
Um único `<ThreeCanvas>` montado a apresentação inteira (nunca remontar), com "sets" ligados por horário: objeto-herói do tema modelado com primitivas (LatheGeometry, ExtrudeGeometry), materiais PBR, `RoomEnvironment` via PMREM, ACES, sombras falsas por textura, ≤ 6 luzes animadas por intensidade (nunca ligar/desligar luzes — evita recompilar shaders), geometria estática mesclada/instanciada, `gl.compileAsync` no início. `frameloop='never'` + canvas escondido quando as cenas 2D opacas cobrem tudo. No modo QA, renderizar sob demanda (uma vez por seek). Combine **âncoras de tela** fixas entre 3D, personagem e cenas (ex.: "personagem com os pés em (560, 975), 560 px"). Cuidado: `half` é palavra reservada em GLSL.

## 8. Multiagentes com orquestrador

Você é o orquestrador: monta o esqueleto, `BRIEF.md` (tom, tokens, posse de arquivos, interfaces, coreografia e texto literal por seção, âncoras, regras de QA, formato do relatório), o rosto, as transições, o player e a integração. Agentes típicos, cada um dono só dos seus arquivos:
- MÍDIA (recortes e vídeos), PERSONAGEM (rig + loops + folha), 3D (palco), CENAS A, CENAS B.
- Crie stubs com a interface final (ex.: personagem) para as cenas importarem desde o início.

**Orçamento de uso (lição aprendida):** 5 agentes Opus em paralelo esgotaram o limite de 5 horas em ~25 min, duas vezes. Então:
- Rode no máximo 2–3 agentes ao mesmo tempo; use modelo mais leve (sonnet) para cenas de layout com mídias e para a parte de mídia.
- Exija QA econômico no prompt: folhas de contato (`--sheet`, ler só a folha), no máximo 2 frames em tamanho cheio por rodada, no máximo 3 rodadas.
- Quando um agente parar por limite, retome com SendMessage (ele guarda o contexto) em vez de criar outro.
- Repasse entre agentes os pedidos de ajuste (ex.: "a cena precisa do avião visível até 29 s").

## 9. Captura frame a frame (QA)

`scripts/shot.mjs`: sobe um Vite próprio (porta 0, `hmr:false`, `watch.ignored:['**/*']`), abre Chromium do Playwright 1920×1080, `preview.html?mod=…&qa=1`, espera `window.__ready`, para cada tempo chama `window.__seek(frame)` (seek + 2 rAF + imagens completas) e tira JPEG q88 (`timeout: 180000`); `--sheet` monta folha com ImageMagick; imprime erros do console. Use um **semáforo** de 2 vagas (mkdir de diretórios-lock com expiração) porque vários agentes capturam ao mesmo tempo numa máquina de 2 CPUs.
- Flags padrão: `--use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist --autoplay-policy=no-user-gesture-required`.
- Retângulos pretos em colagens grandes no SwiftShader são artefato do renderizador: confira com `SHOT_ARGS="--disable-gpu --disable-gpu-compositing"` antes de "consertar" a cena.
- Integração: capture todos os beats + meio de cada transição na apresentação inteira (`--mod full`), monte uma folha, revise você mesmo (e, em trabalho de alto risco, um agente revisor sem contexto). Corrija sobreposições, cortes, texto ilegível, estados intermediários feios.
- O renderizador de teste não mede fluidez: recomende à pessoa testar no computador e na tela reais.

## 10. Publicação

1. `scripts/package.mjs`: `vite build --mode single` (tudo inline, `assetsInlineLimit` alto), extrai `<style>`/`<script>` e gera um **fragmento** (o host do Artifact acrescenta doctype/head/body): `<title>`, `<meta name="claude:viewport-fit-sides" content="cover">`, estilos, `<div id="root">`, `<script type="module">`; copia `public/media` e `public/avatar` para `release/`.
2. Publique `release/index.html` com o Artifact tool, `root: release`, `files` mapeando cada `media/…` e `avatar/…`, `icon` genérico, descrição de uma frase.
3. Se a sessão começou num canvas Design: o canvas guarda o plano de voo/roteiro (artboard em markup), a folha do personagem e um storyboard com os frames dos beats (imagens enviadas como assets) — e um card de link (`notes` com `kind:"link"`, `linkKind:"motion"`, 120 px abaixo do primeiro artboard) para a apresentação.
4. Lembre que os links são privados até a pessoa compartilhar.

## 11. Entrega e perguntas finais
Diga em poucas linhas o que foi feito e como apresentar (abrir no Chrome/Edge, clicar e apertar F, rolar ou ← →, deixar carregar uma vez antes). Faça as perguntas que ficaram (o personagem ficou bom? manter extras deduzidos? interpretações de texto corretas?) com opções clicáveis e aplique as respostas.