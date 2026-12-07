# Comandos

Troque o que está entre `< >`. O link do Flow é o da aba em que você quer gerar. Veja como achar em `FLOW.md`.

## Claude Code e Antigravity

### Criar uma história nova

```
/estilo-zelva história de <tema>, <15 ou 30> segundos, voz em português. Gere no Flow nesta aba: https://flow.google.com/u/<N>/project/<id>
```

Exemplo:

```
/estilo-zelva história de um pescador que ficou 76 dias à deriva, 30 segundos, voz em português. Gere no Flow nesta aba: https://flow.google.com/u/0/project/<id>
```

Sem tema, peça ideias primeiro:

```
/estilo-zelva me dá 3 ideias de história com gancho forte
```

### Refazer um Short igual ao original

```
/estilo-zelva refaz este short: <link>, os primeiros <15> segundos, sem logo, voz em português. Gere no Flow nesta aba: https://flow.google.com/u/<N>/project/<id>
```

Para refazer com outro modelo de vídeo, diga qual:

```
/estilo-zelva refaz este short: <link>, 15 segundos, use o Omni 1.1 em takes de 6 segundos. Aba do Flow: https://flow.google.com/u/<N>/project/<id>
```

### Só os prompts, sem gerar nada

Este é o modo B: você gera sozinho onde quiser.

```
/estilo-zelva refaz este short: <link>, 15 segundos, modo B, só os prompts para o Flow
```

A IA entrega uma página com a folha de estilo, os quadros da referência, os prompts com botão de copiar e o passo a passo de cada plano.

### Corrigir um trecho

```
/estilo-zelva o plano de <10 a 12 s> ficou com cara de 3D, gera de novo só ele
```

```
/estilo-zelva confere o take <arquivo.mp4> contra a folha e me diz se tem cara de 3D
```

## Modo guiado (sem automação, qualquer IA)

Use quando a IA não consegue mexer no navegador. Ela planeja e confere, e você gera no Flow.

```
Estilo Zelva, modo guiado: quero produzir um vídeo de <tema ou link>, <15> segundos. Me conduz etapa por etapa: roteiro, Frame 1 e Frame 2 de cada take, vídeo no Omni e montagem no CapCut. Minha aba do Flow é https://flow.google.com/u/<N>/project/<id>
```

**Como a conversa anda:**
1. A IA mostra as 5 etapas e pergunta o que falta.
2. Ela entrega o roteiro, com o tempo de cada frase.
3. Para cada take:
   - **Frame 1:** a IA manda um cartão com o que anexar, onde clicar e o prompt. Você gera e manda a imagem, e ela aprova ou pede para refazer.
   - **Frame 2:** igual, anexando também o Frame 1.
   - **Vídeo:** a IA manda o cartão do Omni (modo Frames, Frame 1 no Início e Frame 2 no Fim, 6 s, 10 créditos). Você gera e manda o vídeo, e ela confere se ficou com cara de 3D.
4. No fim, a IA manda a tabela de montagem, com os trechos, as velocidades, a legenda e o áudio.

Para continuar depois de mandar um resultado:

```
Aqui está o Frame 1 do take <n>. Confere e me manda o próximo.
```

O exemplo completo de como fica está em `skills/estilo-zelva/exemplo-v28/PLANO.md`.

## ChatGPT ou Gemini (web)

Primeiro crie o GPT ou o Gem com `skills/estilo-zelva/adaptadores/chatgpt-gemini/instrucoes.md`. Depois mande uma destas mensagens.

Para criar:

```
Estilo Zelva: cria uma história de <tema>, 30 segundos. Me dá o roteiro, os planos e os prompts de imagem e de vídeo de cada plano.
```

Para refazer: anexe o vídeo, ou prints a cada 0,25 s, e escreva:

```
Estilo Zelva: refaz este vídeo plano a plano, os primeiros 15 segundos. Me dá os prompts de cada plano e as legendas com o tempo.
```

## O que esperar

1. Primeiro a IA mostra a lista do que vai fazer.
2. Depois mostra os planos.
3. Antes de gastar créditos, informa o custo e pede autorização.
4. No fim, entrega o vídeo e, quando há referência, uma comparação lado a lado com o original.
