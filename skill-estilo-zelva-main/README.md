# Skill Estilo Zelva

**Agente de IA que faz Shorts virais no estilo do Zelva Studio, de graça.** Funciona no Claude, no ChatGPT, no Gemini e no Google Antigravity.

Você cola o link de um Short viral, ou só dá um tema, e o agente faz o resto:

1. analisa o vídeo de referência quadro a quadro;
2. escreve o roteiro e divide em planos;
3. gera as imagens de cada plano com a folha de estilo anexada;
4. anima cada plano no Google Flow, usando os créditos diários grátis;
5. monta o vídeo com voz e legenda.

![Folha de estilo](folha_zelva.jpg)

*Quadros gerados com este agente. Não são quadros do Zelva Studio.*

Tutorial completo no YouTube: **[LINK DO VÍDEO]**

---

## O que vem no pacote

Comece por aqui: [LEIA-ME.md](LEIA-ME.md) (o pacote todo), [COMANDOS.md](COMANDOS.md) (comandos prontos para criar e para refazer) e [FLOW.md](FLOW.md) (como usar o Google Flow de graça).

| Pasta | O que é |
|---|---|
| `skills/estilo-zelva/` | O agente do estilo: folha de estilo, 9 quadros de referência, bloco de prompt, regra anti-3D, modo guiado e um exemplo real aprovado, take a take. |
| `skills/recriar-short/` | O motor que recria qualquer Short plano a plano, com os scripts de análise, voz, prova de estilo e montagem. O `estilo-zelva` usa este motor. |

## Como instalar

### Claude (Claude Code)
Copie as duas pastas de `skills/` para a pasta de skills do Claude:

- Windows: `%USERPROFILE%\.claude\skills\`
- Mac e Linux: `~/.claude/skills/`

Depois é só pedir "faz um Short no estilo Zelva" ou digitar `/estilo-zelva`.

### Google Antigravity
1. Copie a pasta `skills/` inteira para o seu workspace.
2. Copie os arquivos de `skills/*/adaptadores/antigravity/.agent/workflows/` para `.agent/workflows/` do workspace.
3. Use `/estilo-zelva` ou `/recriar-short`.

### ChatGPT (GPT personalizado) ou Gemini (Gem)
Siga [`skills/estilo-zelva/adaptadores/chatgpt-gemini/instrucoes.md`](skills/estilo-zelva/adaptadores/chatgpt-gemini/instrucoes.md). Lá estão o texto para colar em "Instruções" e a lista dos arquivos que vão em "Conhecimento". Nessas IAs o agente trabalha no **modo guiado**: ele te passa os prompts de cada etapa, você gera no Google Flow e devolve o resultado para ele conferir.

### Codex, Cursor e outros agentes com terminal
Coloque a pasta `skills/` no projeto e diga: "siga skills/estilo-zelva/SKILL.md".

## O que precisa estar instalado

Só para os scripts (Claude Code, Antigravity e agentes com terminal):

- Python 3: `pip install pillow numpy edge-tts`
- [ffmpeg](https://ffmpeg.org)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp), para baixar o vídeo pelo link

Para gerar imagens e vídeos: [Google Flow](https://labs.google/flow), com os créditos diários grátis.

## Teste rápido

```
python skills/recriar-short/scripts/analisar.py "https://youtube.com/shorts/XXXX" trabalho --dur 10
```

Esse comando cria em `trabalho/` os quadros, as folhas numeradas, os cortes detectados e o esqueleto do plano.

## Regras do estilo

- 2D ilustrado: contorno de nanquim grosso, cor chapada, cenário pintado com profundidade e luz dourada. Nunca 3D, nunca CGI.
- A folha de estilo vai anexada em toda geração de imagem e de vídeo.
- Nada de nome ou logo "Zelva" no vídeo final. Zelva é o nome do estilo, não a sua marca.
- Créditos só com a sua autorização. O agente nunca digita senha e nunca clica em upgrade.

## Também do Gabriel Workspace

- **[Cartoon Studio](https://cartoon-estudio.pages.dev)**: app de animação viral com IA para Windows e celular. O estilo Zelva chega em breve.
- Instagram: [@gabriel.workspace](https://instagram.com/gabriel.workspace)

## Aviso

Projeto independente, sem ligação com o Zelva Studio. "Zelva" aparece só para descrever o estilo visual que inspirou o agente. Este repositório não traz nenhum quadro ou vídeo do Zelva Studio. Use o agente para criar histórias suas e respeite os direitos autorais de quem você usar como referência.

## Licença

[MIT](LICENSE). Pode usar, modificar e compartilhar, mantendo o aviso de copyright.
