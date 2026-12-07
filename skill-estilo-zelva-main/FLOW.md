# Google Flow: aba certa, créditos e modos

O vídeo é gerado no Google Flow (https://flow.google.com), que tem uso grátis todo dia.

## 1. A aba certa: a conta está no URL

O endereço de um projeto do Flow tem este formato:

```
https://flow.google.com/u/<N>/project/<id-do-projeto>
```

- **`u/<N>` é a conta Google.**
  - `u/0` é a primeira conta logada no navegador, `u/1` a segunda, e assim por diante.
- **Os créditos são de cada conta.** Se a IA usar a aba de outra conta, ela gasta o crédito errado ou dá "sem créditos". Esse é o erro mais comum.
- **`project/<id>` é o projeto.** Tudo que é gerado fica dentro dele.

### Como pegar o link certo

1. Abra o Flow e confira no canto de cima, no avatar, se é a conta que tem créditos.
2. Para trocar de conta, troque o número em `/u/0/` por `/u/1/` no endereço, ou escolha a conta no menu do avatar.
3. Abra ou crie um projeto, de preferência um por vídeo.
4. Copie o endereço completo da barra e mande para a IA junto com o comando. Exemplo:

   ```
   Gere no Flow nesta aba: https://flow.google.com/u/1/project/<id>
   ```

5. Deixe essa aba aberta no Chrome se a IA for operar o navegador. Se houver outras abas do Flow abertas, avise qual não usar, ou feche as outras.

## 2. Créditos (conta grátis)

São 50 créditos por dia. Eles renovam num horário fixo, que aparece no menu da conta.

| O que gera | Custo |
|---|---|
| Imagem com Nano Banana | 0 |
| Vídeo Omni 1.1 Flash, 6 s em 720p | 10 |
| Vídeo Omni 1.1 Flash, 10 s em 720p | 15 |
| Vídeo Veo 3.1 Lite, 8 s em 720p | 10 |

- Um Short de 15 s costuma usar 3 takes de 6 s, ou seja, 30 créditos.
- Os preços podem mudar. A IA confere o custo na tela antes de gerar e pede autorização.
- Ninguém clica em upgrade.

## 3. Como gerar cada plano

1. **Imagem:** gere o quadro inicial e o quadro final do plano. Anexe sempre a folha de estilo (`folha_zelva.jpg`) e, quando houver, o quadro do vídeo de referência.
2. **Vídeo:**
   - escolha o modo **Frames**;
   - em "Início", ponha o quadro inicial, e em "Fim", o quadro final;
   - formato 9:16;
   - cole o prompt de vídeo.
3. Prefira takes de cerca de 6 s, com o início e o fim próximos. Takes longos, com vários planos num vídeo só, tendem a perder o estilo.
4. **Baixar:** botão direito no item, depois "Fazer o download". Escolha 1K para imagem e 720p para vídeo.

## 4. Erros comuns

| Problema | O que fazer |
|---|---|
| "Esta geração talvez viole nossas políticas" ao usar o quadro da referência | Não troque por texto puro, porque fica diferente. Use um prompt de edição neutro com o quadro anexado: `Remove the yellow subtitle text and any white title text from this image, and remove the word '<MARCA>' wherever it appears, leaving plain unlettered surfaces. Keep everything else exactly the same.` |
| Take com cara de 3D: chama realista, pele com textura, sombra macia, boneco de massinha | Corte o trecho na edição ou gere de novo. Confira se o prompt tem a frase final que proíbe 3D e não tem a palavra "3D" em outro lugar. |
| "Sem créditos" com crédito na conta | A aba é de outra conta. Confira o `/u/<N>/` no URL. |
| Flow pede login | Faça você mesmo. A IA nunca digita senha. |
| Aparece uma janela de upgrade | Feche com Esc. |
