# Apresentação animada guiada por scroll — skill para o Claude

Uma skill que ensina o Claude a montar **apresentações cinematográficas em que o scroll do mouse avança a história**: cada giro da rodinha move a linha do tempo de uma animação feita em [Remotion](https://www.remotion.dev/), com transições temáticas, cenas em 3D, fotos e vídeos reais e um **personagem animado com o rosto de quem apresenta**.

Foi criada a partir da apresentação *Mendão a Bordo*, que usou o tema de um hangar de aviação, e serve para qualquer assunto: apresentação pessoal num time novo, onboarding, lançamento de produto, retrospectiva de projeto ou história de uma área.

![Grade com 10 momentos da apresentação de exemplo](exemplos/capa-grade.jpg)

## O que a skill faz

- **Briefing curto:** faz só as perguntas que mudam o resultado, como o tema visual, a tela onde vai passar e dúvidas de texto.
- **Roteiro em trechos:** cada trecho é um "lugar" do tema, com uma transição própria e pontos de pausa onde quem apresenta fala.
- **Direção de arte:** paleta, tipografia e linguagem de movimento ligadas ao tema, sem cara de template.
- **Personagem com o rosto real:** recorte da foto, corpo vetorial animado (andar, acenar, sentar, segurar objetos) e uma folha de personagem para aprovação.
- **Mídias:** recorte de prints de celular e de stories e vídeos curtos em loop.
- **3D com Three.js** (via `@remotion/three`): um palco único com o objeto principal do tema.
- **Vários agentes com um orquestrador:** mídia, personagem, 3D e cenas trabalham em paralelo, e o orquestrador integra tudo e revisa.
- **Revisão frame a frame:** captura automática dos momentos-chave antes de publicar.
- **Publicação:** um HTML único com as mídias ao lado, publicado como artefato no Claude, mais um canvas com roteiro, personagem e storyboard.

## Exemplos

| | |
|---|---|
| ![Abertura com o hangar](exemplos/01-abertura.jpg) | ![Título sobre o avião 3D](exemplos/02-novo-tripulante.jpg) |
| ![Personagem apresentando o apelido com gráfico](exemplos/03-matheus-ou-mendao.jpg) | ![Cartão de embarque com dados pessoais](exemplos/04-cartao-de-embarque.jpg) |
| ![Cockpit: personagem calmo](exemplos/05-cockpit-calmo.jpg) | ![Painel de alerta com animações em loop](exemplos/06-turbulencias.jpg) |
| ![Trajetória profissional ao lado do motor 3D](exemplos/07-trajetoria.jpg) | ![Especialidades na planta do motor](exemplos/08-especialidades.jpg) |
| ![Contador de 436 dias com peão 3D](exemplos/09-xadrez-436-dias.jpg) | ![Encerramento](exemplos/10-encerramento.jpg) |

Folha do personagem (poses e animações em loop):

![Folha de personagem](exemplos/folha-de-personagem.jpg)

## Como instalar

**No Claude (claude.ai / app):** em *Configurações → Capacidades → Skills*, envie a pasta `apresentacao-scroll-animada/` compactada em `.zip`, ou peça ao Claude para criar a skill colando o conteúdo de [`SKILL.md`](apresentacao-scroll-animada/SKILL.md).

**No Claude Code:** copie a pasta para `~/.claude/skills/`:

```bash
git clone https://github.com/matheusmendesd2/Skill-Scroll-Animation-.git
cp -r Skill-Scroll-Animation-/apresentacao-scroll-animada ~/.claude/skills/
```

## Como usar

Peça algo como:

> Use a skill apresentacao-scroll-animada para montar a minha apresentação de boas-vindas ao time. Tema: estação espacial. Seguem minhas fotos, vídeos e os tópicos de cada parte.

Mande junto as fotos, os vídeos e os tópicos. O Claude devolve o roteiro, a folha do personagem para aprovação e, no fim, o link da apresentação.

**Na hora de apresentar:** abra o link no Chrome ou no Edge, clique na página e aperte **F** para a tela cheia. Role o mouse para avançar, ou use **← →** / o passador de slides para ir de pausa em pausa.

## Dicas

- **Limite de uso:** é um trabalho pesado. Rode no máximo 2 ou 3 agentes ao mesmo tempo e use um modelo mais leve nas cenas de layout. A skill já orienta isso.
- **Fluidez:** teste no computador e na tela reais antes do dia. O renderizador usado nas capturas automáticas não mede se a animação fica fluida.
- **Licença do Remotion:** é gratuita para pessoas físicas e empresas pequenas. Empresas maiores precisam de [licença](https://www.remotion.dev/license).

## Estrutura

```
apresentacao-scroll-animada/SKILL.md   a skill
exemplos/                              prints da apresentação de exemplo
```
