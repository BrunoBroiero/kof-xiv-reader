# KOF XIV Reader

[English](README.md) · [Español](README.es.md) · [Deutsch](README.de.md) ·
[Français](README.fr.md) · [Italiano](README.it.md) · **Português** ·
[日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) ·
[繁體中文](README.zh-TW.md)

> Esta tradução não foi revisada por uma pessoa falante de português. Correções são
> bem-vindas.

Um mod de leitor de tela para **THE KING OF FIGHTERS XIV** (Steam, PC). Ele lê os menus, a
história, as listas de comandos, os desafios e o texto da tela com o leitor de tela que você
já usa (NVDA, JAWS, ...), no idioma em que o jogo está.

Por Bruno Broiero, com a ajuda de Claude.

## O que ele faz

- **Menus e opções**: a tela em que você está, a entrada em foco e sua descrição, cada
  configuração e seu valor.
- **Controles**: qual dispositivo cada jogador usa e a que cada ação está atribuída, tanto
  teclas do teclado quanto botões do controle.
- **Modo história**: cada linha de diálogo e cada final.
- **Listas de comandos**: como cada golpe é executado, em cinco notações (F10 alterna).
- **Desafios e tutorial**: o combo pedido, passo a passo, e o texto de cada lição.
- **Seleção de personagem, dados do jogador, galeria, menus online e replays.**
- **Descrições**: com o cursor sobre um personagem ou um cenário, F2, F3 ou o analógico direito dizem como ele é.
- **A luta, a pedido**: vida, barras de poder e o relógio do ataque de tempo (veja as
  teclas).
- **Avisos, confirmações e mensagens do sistema**, onde aparecerem.

## Download

A versão mais recente está em [Releases](../../releases): um zip com os três arquivos
abaixo e este README em todos os idiomas do jogo.

## Instalação

É preciso a versão Steam para PC de KOF XIV, Windows x64 e um leitor de tela em execução.

**Só há suporte para cópias oficiais.** O mod foi feito para a versão oficial atual do jogo. Em uma cópia crackeada, modificada ou desatualizada ele pode funcionar mal, e os problemas que só acontecem nela não serão corrigidos.

Copie os três arquivos do zip para a pasta do jogo, ao lado de `kofxiv.exe`:

```
winmm.dll
prism.dll
tolk.dll
```

Inicie o jogo. O mod diz "KOF XIV Reader" assim que está funcionando. Nenhum arquivo do
jogo é modificado ou renomeado.

Para desinstalar, apague esses três arquivos, e a pasta `docs` se estiver lá.

## Teclas

Fora de uma luta:

| Tecla | O que faz |
|-------|-----------|
| F1, ou analógico direito para a esquerda ou a direita | Lê tudo o que a tela tem para ler |
| F2, ou analógico direito para cima | Item anterior |
| F3, ou analógico direito para baixo | Próximo item |
| Cima / Baixo | O mesmo que F2 e F3, nas telas em que as setas não movem nada: listas de comandos, tabelas, créditos |
| F10, ou clique do analógico direito | Muda como os comandos são ditos, entre cinco notações |

Em uma luta, as mesmas teclas leem a vida e as barras de power (POWER) do jogo:

| Tecla | O que faz |
|-------|-----------|
| F1, ou clique do analógico direito | Os dois jogadores: vida e power. No Ataque ao tempo, o tempo decorrido |
| F2, ou analógico direito para a esquerda | Vida do jogador 1 |
| F3, ou analógico direito para cima | Power do jogador 1 |
| F4, ou analógico direito para a direita | Vida do jogador 2 |
| F5, ou analógico direito para baixo | Power do jogador 2 |
| F10 | Muda a notação dos comandos |

Em um desafio e no tutorial, as teclas continuam lendo o combo e a lição, não a vida:
veja a próxima seção.

Sempre:

| Tecla | O que faz |
|-------|-----------|
| F11, ou os dois cliques dos analógicos juntos | Desliga o leitor e o liga de novo. Cada partida começa com o leitor ligado |
| F7 | Para de falar |
| F8 | Diz qual leitor de tela o mod encontrou |
| F9 | Marca este momento no log, em silêncio: "o problema está aqui" |

## O que F1, F2, F3 e o analógico direito leem

Muitas telas mostram mais do que está sob o cursor: uma lista de comandos, a tabela de um
resultado, os créditos, o combo de um desafio. O mod não lê tudo isso ao chegar, porque
seria longo demais. Ele guarda e entrega com estas teclas: F3 avança um item, F2 volta ao
anterior e F1 diz tudo de uma vez. No fim, F3 não diz nada: é assim que se sabe que não
há mais. No controle, o analógico direito faz o mesmo: baixo é F3, cima é F2, esquerda ou
direita é F1.

O que é um item depende da tela:

- **Lista de comandos** (pelo menu de pausa): cada golpe com seu comando. Cima e Baixo
  também funcionam. Esquerda e Direita mudam de página, como no jogo. F10 muda a notação
  e repete o golpe na nova.
- **Desafio**: cada passo do combo. Ao começar, o combo é dito inteiro. Durante a luta,
  teclas e analógico ficam com o combo em vez da vida: F3 ou analógico para baixo o
  próximo passo, F2 ou para cima o anterior, F1 ou para um lado o combo inteiro, e o
  clique muda a notação. As setas movem o lutador, não o leitor. Se abrir a lista de
  comandos pela pausa, as teclas leem a lista; ao fechá-la, o combo volta.
- **Tutorial**: cada frase da lição. Teclas e analógico como em um desafio.
- **Resultado**, ao fim de uma luta: a fala do vencedor é dita sozinha, e também é a
  primeira linha do que fica guardado, então as teclas a repetem. Depois vêm os bônus e
  os pontos, uma linha por item.
- **Créditos**: longos demais para ler na velocidade da tela. F3 e F2 percorrem por
  páginas.
- **Dados do jogador**: os dados do personagem e os ranks, uma linha por item. O perfil
  só se lê com F1 a F3, porque ali as setas movem o menu.
- **Selecionar ordem**: F1 repete contra quem é a luta.
- **Avisos**: F1 diz a mensagem, seus detalhes se houver, e a opção selecionada. F2, a
  mensagem e a opção. F3, só os detalhes.

## As cinco formas de dizer um comando

No jogo, um comando é uma fila de desenhos: setas, botões, um mais. O mod transforma essa
fila em palavras e, como cada jogador chega de um lugar diferente (o fliperama, os fóruns,
ou nenhum deles), oferece cinco formas de ouvir a mesma coisa. F10, ou um clique do
analógico direito, alterna entre elas, e a escolhida fica guardada para a próxima vez.

O mesmo comando, um quarto de círculo para frente e soco forte, nas cinco:

| Notação | Como soa |
|---|---|
| Normal | baixo, diagonal baixo frente, frente mais Soco forte |
| Arcade | quarto de círculo frente, Soco forte |
| Arcade simplificado | QCF, C |
| FGC | 2 3 6, Soco forte |
| FGC simplificado | 2 3 6, C |

- **Normal** nomeia cada seta e não pressupõe nada. É a mais longa de ouvir e a primeira a
  usar: uma diagonal se chama diagonal, então uma entrada nunca é confundida com duas.
- **Arcade** nomeia a forma que a mão desenha em vez das setas por onde ela passa: quarto
  de círculo, meio círculo, dragon punch e seus inversos. É como os jogadores dizem um
  comando em voz alta.
- **FGC** usa os números do teclado numérico, os que a comunidade escreve: 2 é baixo, 6 é
  frente e 3 a diagonal entre os dois. Frente é para onde o seu lutador olha, então os
  números não mudam quando você troca de lado.
- **Simplificado** não acrescenta nada próprio, encurta as duas acima: a forma passa a ser
  o que um jogador escreve (QCF, HCB, DP) e os botões passam a ser as letras do gabinete,
  A soco fraco, B chute fraco, C soco forte, D chute forte. É a mais rápida de ouvir,
  quando a abreviação já é sua.

Dois botões desenhados juntos são pressionados ao mesmo tempo, e vão unidos por um mais em
todas as notações. Uma sequência de setas que nenhuma forma explica é lida seta por seta:
mais longa, mas nunca errada.

## Relatar um problema

Pressione **F9** no momento em que algo for lido errado, feche o jogo normalmente e envie
`KofXIVReader.log` da pasta do jogo (a sessão anterior fica guardada como
`KofXIVReader.prev.log`). Não é preciso anotar o que você ouviu: o log tem as palavras
exatas.

## Código-fonte

O código ainda não é público; será quando o mod estiver consolidado no uso. O que é
publicado aqui é livre para baixar e usar.

O mod traz dois arquivos que não são dele, `prism.dll` e `tolk.dll`, ambos do
[PRISM](https://github.com/ethindp/prism) sob a Mozilla Public License 2.0: veja
[THIRD-PARTY.md](THIRD-PARTY.md).

## Traduções

Este README é publicado em todos os idiomas do jogo. Só as versões em inglês e espanhol
foram revisadas por um falante; correções às outras são bem-vindas.
