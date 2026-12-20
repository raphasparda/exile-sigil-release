<p align="center"><img src="images/eye.svg" width="140" alt="Olho animado, logo do Exile Sigil" /></p>

# Exile Sigil

**Overlay para Path of Exile 2: mostra a sua build, avalia itens com uma tecla e guia a campanha por cima do jogo.**

[![Versão mais recente](https://img.shields.io/github/v/release/raphasparda/exile-sigil-release?label=vers%C3%A3o&color=8b1a1a)](https://github.com/raphasparda/exile-sigil-release/releases/latest)

> **English summary.** Exile Sigil is a Windows overlay for Path of Exile 2, in Portuguese and English. It shows the next passive point of the build you follow, rates any item with one key, simulates crafting, changes the sounds of your loot filter and times the campaign. [Download the latest `ExileSigil-Setup`](https://github.com/raphasparda/exile-sigil-release/releases/latest). This repository only holds the installers.

**[Baixar a versão mais recente](https://github.com/raphasparda/exile-sigil-release/releases/latest)** · só para Windows · em português e inglês

<p align="center"><img src="images/app.gif" width="860" alt="A janela do Exile Sigil: árvore, itens e gemas da build, guia da campanha e filtro de loot" /></p>

## Instalação

1. Na página da [versão mais recente](https://github.com/raphasparda/exile-sigil-release/releases/latest), baixe o arquivo **`ExileSigil-Setup`**. Os outros arquivos são usados pela atualização automática.
2. Abra o arquivo. O Windows pode mostrar o aviso "O Windows protegeu o computador", porque o instalador não tem assinatura digital. Se você baixou desta página, clique em **Mais informações** e em **Executar assim mesmo**.
3. No jogo, nas opções de vídeo, use **Tela cheia sem borda** (Windowed Fullscreen). Em tela cheia exclusiva, o overlay não aparece.

Depois disso, o app se atualiza sozinho: baixa a versão nova e mostra um botão no alto da janela. Ele instala quando você clica no botão ou fecha o app. Para procurar na hora, use **Procurar atualização**, no mesmo lugar.

## Primeiro uso

1. Abra o Exile Sigil. Um **olho** aparece por cima de tudo: clique nele para abrir e fechar a janela.
2. Na aba **Build**, cole o código do Path of Building 2 ou um link do pobb.in. Também dá para arrastar o arquivo exportado do mobalytics.gg.
3. Entre no jogo com o personagem. O app acompanha o nível e a área sozinho.
4. Passe o mouse em um item e aperte `Y`.

## O que ele faz

### Avalia o item embaixo do mouse

Aperte `Y` e o cartão diz se o item serve para a sua build, o quanto cada mod chegou perto do máximo, se vale craftar e, quando há cotação, o preço.

<p align="center"><img src="images/item.gif" width="760" alt="A tecla Y abre, ao lado do mouse, o cartão com a avaliação do item" /></p>

### Compara dois itens

Segure `Y` em um item para fixá-lo. Depois, aperte `Y` no outro: os dois aparecem frente a frente, com o que você ganha e o que perde.

<p align="center"><img src="images/comparar.gif" width="760" alt="Segurar Y fixa um arco, e Y em outro mostra os dois frente a frente, com a resposta Melhor que o fixado" /></p>

### Simula craft sem gastar moeda

Escolha a base, clique em orbs, essências e omens e veja o que sai e quanto custaria. O jogo não divulga o peso de cada mod, então o simulador dá a mesma chance a todos.

<p align="center"><img src="images/craft.gif" width="860" alt="Aba Craft: cada moeda clicada muda o amuleto, e o gasto é somado embaixo" /></p>

### Troca os sons do filtro de loot

Use o seu filtro ou o do NeverSink e escolha o som de cada tier. O pacote El Gato já vem no app, e há outros 28 para baixar com um clique. O app salva uma cópia, e o seu filtro original não muda.

<p align="center"><img src="images/filtro.gif" width="860" alt="Aba Filtro de loot: o pacote El Gato é escolhido, três sons são marcados nas moedas e o filtro é salvo" /></p>

### E também

- **Árvore passiva:** o próximo ponto da build, o caminho até ele e os pontos que sobram.
- **Guia da campanha:** para onde ir, os bônus permanentes de cada ato e um cronômetro que pode flutuar sobre o jogo.
- **Meu personagem:** com o [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2/releases/latest) instalado, traz as suas peças, gemas e árvore.
- **Mercado:** o site de trade oficial aberto dentro do app.
- **Sussurros:** um pedido de compra vira um cartão com as respostas prontas para copiar.
- **Opinião de IA:** opcional e desligada por padrão. Precisa do Claude Code ou de uma chave da API do Claude.

## O que ele lê e envia

- **No jogo:** o app lê o texto do item copiado, o registro que o próprio jogo grava (`Client.txt`) e, na aba Filtro de loot, os seus filtros. Ele não lê a memória do jogo nem altera os arquivos dele. Ao salvar o filtro, grava a cópia e os sons na pasta do jogo em Documentos.
- **Tecla:** a única enviada ao jogo é um `Ctrl+C` para copiar o item, uma vez a cada aperto do seu atalho. Se preferir, desligue o atalho em **Config** e copie o item você mesmo.
- **Seus dados:** ficam em `%APPDATA%\Exile Sigil`, no seu computador. A internet é usada para atualizações, preços, imagens, busca de builds, download de sons e filtros, Mercado e login do Path of Building 2. Se você ligar a opinião de IA, a build, o item e os dados do personagem usados na pergunta vão para o Claude.

A GGG não autorizou nem avaliou este app. As regras dela estão na [página para desenvolvedores](https://www.pathofexile.com/developer/docs).

## Problemas comuns

| Problema | O que fazer |
| --- | --- |
| O overlay não aparece por cima do jogo | Use **Tela cheia sem borda** nas opções de vídeo do jogo. |
| O guia e o cronômetro não andam | Em **Config**, informe o caminho do `Client.txt`. Ele fica na pasta `logs` da instalação do jogo. |
| O som novo não toca no jogo | Clique em **Salvar** na aba Filtro de loot. No jogo, escolha o filtro que começa com **Exile Sigil** ou recarregue, se ele já estava escolhido. |
| O som do filtro está baixo no jogo | Na aba Filtro de loot, aumente o **Volume geral**, clique em **Salvar** e recarregue o filtro no jogo. |
| O `y` não sai no chat do jogo | Em **Config**, troque a tecla do item por uma combinação, como `Alt` + `Y`. |

Achou outro problema? [Abra uma issue](https://github.com/raphasparda/exile-sigil-release/issues) e conte o que aconteceu e qual é a sua versão.

## Créditos

- **Árvore, gemas e importação do personagem:** [Path of Building PoE2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) (MIT).
- **Textos em português e ícones:** [poe2db.tw](https://poe2db.tw) (CC BY-NC-SA 3.0).
- **Dados e imagens de itens:** [RePoE](https://github.com/repoe-fork/repoe-fork). **Arte da árvore:** [Grinding Gear Games](https://github.com/grindinggear/poe2-skilltree-export).
- **Preços:** [poe.ninja](https://poe.ninja).
- **Filtro de loot:** [NeverSink](https://github.com/NeverSinkDev/NeverSink-Filter-for-PoE2) (MIT).
- **Sons do pacote El Gato:** falas do streamer El Gato, de áudios publicados no [Myinstants](https://www.myinstants.com/pt/search/?name=el+gato). Os direitos são de quem criou.
- **Rota da campanha:** [poe2-campaign-route](https://github.com/Celteron/poe2-campaign-route) (MIT).

Projeto de fã, sem vínculo com a Grinding Gear Games. Path of Exile 2 é marca da Grinding Gear Games.

## Autores

Raphael, [SPARDA.dev](https://github.com/raphasparda), e Gabriel Renan ([Okumagr](https://github.com/Okumagr)). Todos os direitos reservados.
