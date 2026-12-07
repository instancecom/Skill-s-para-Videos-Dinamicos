# Pacote Estilo Zelva

Com este pacote, uma IA faz Shorts de história ilustrada no estilo Zelva. O estilo é 2D, com contorno de nanquim, cor chapada e cenário pintado com luz quente, e nunca sai com cara de 3D.

Ele serve para duas coisas:
- **Criar** uma história nova nesse estilo.
- **Refazer** um Short de referência plano a plano, igual ao original.

A IA não precisa adivinhar o estilo. Ela recebe `folha_zelva.jpg`, uma folha com 9 quadros reais de vídeos aprovados, anexada em toda geração de imagem e de vídeo.

## O que tem aqui

| Arquivo | Para que serve |
|---|---|
| `folha_zelva.jpg` | A folha de estilo. É a referência visual. |
| `COMANDOS.md` | Os comandos prontos para criar e para refazer. |
| `FLOW.md` | Como usar o Google Flow: a aba certa pelo URL, créditos, modos e erros comuns. |
| `skills/estilo-zelva/` | A skill do estilo: a folha, os 9 quadros soltos e as regras. |
| `skills/estilo-zelva/MODO-GUIADO.md` | Para quem não tem uma IA que opera o navegador. A IA conduz por etapas (roteiro, Frame 1 e Frame 2 de cada take, vídeo no Omni, montagem) e a pessoa gera no Flow. |
| `skills/estilo-zelva/exemplo-v28/` | Um vídeo real e aprovado, take a take: os frames em imagem, os prompts do Omni, os cortes e as velocidades da montagem, e o vídeo final. |
| `skills/estilo-zelva/PLANO-MODELO.md` | O mesmo formato em branco. |
| `skills/estilo-zelva/referencias-zelva/` | Você gera (não vem no pacote, porque são quadros de outro canal): `python skills/recriar-short/scripts/analisar.py <link do Short> skills/estilo-zelva/referencias-zelva/<nome> --dur 15`. Mostra à IA como o Zelva enquadra, corta e move a câmera. |
| `skills/recriar-short/` | A skill que analisa o vídeo quadro a quadro e monta o resultado. Traz os scripts de voz, legenda, montagem e checagem anti-3D. |

## Como instalar

| IA | Como instalar |
|---|---|
| **Claude Code** | Copie as duas pastas de `skills/` para `%USERPROFILE%\.claude\skills\` no Windows, ou `~/.claude/skills/` no Mac e no Linux. Depois use `/estilo-zelva`. |
| **Antigravity** | Copie a pasta `skills/` para dentro do workspace. Copie também `skills/estilo-zelva/adaptadores/antigravity/.agent/` e `skills/recriar-short/adaptadores/antigravity/.agent/` para a raiz do workspace. Depois use `/estilo-zelva`. |
| **Codex, Cursor e outros agentes com terminal** | Coloque a pasta `skills/` no projeto e diga: "siga skills/estilo-zelva/SKILL.md". |
| **ChatGPT ou Gemini (web)** | Siga `skills/estilo-zelva/adaptadores/chatgpt-gemini/instrucoes.md` para criar um GPT ou um Gem com a folha de estilo. |

## O que precisa estar instalado

Só para as IAs que rodam os scripts. No ChatGPT e no Gemini web não precisa de nada.

- Python 3, com os pacotes do comando: `pip install pillow numpy edge-tts`
- `ffmpeg`
- `yt-dlp`, para baixar o vídeo de referência pelo link

## Regras que a IA segue

- O estilo é sempre o da folha, e nunca 3D. Todo take passa por uma prova lado a lado com a referência antes de entrar no vídeo.
- O nome e o logo "Zelva" não entram no vídeo. "Zelva" é só o nome do estilo.
- A IA usa só o que é grátis (Google Flow) e pede autorização antes de gastar créditos.
- A IA nunca digita senha nem clica em upgrade. Login é com você.
