## Função

A tela em que se encontra a história do jogo, é bem simples, contendo apenas o enredo usado como base para a confecção do jogo.

## Programação da tela

A tela da historia usa um ScrollBar para que se possa ver tudo da tela, é RichText para o Titulo e Wrap para os paragrafos

## Imagens para representar a Tela História

<img width="476" height="1080" alt="image" src="https://github.com/user-attachments/assets/343aeeb9-67a4-4a9a-aca7-af9d53fdba01" />

## Widgets usadas

Widgets | Função
-- | --
MaterialApp | É a base da aplicação Flutter
Scaffold | Estrutura geral da tela
AppBar | A barra no topo com o título do app
Center | Centraliza os elementos na tela
Column | Organiza os elementos verticalmente
Row | Organiza os elementos horizontalmente
ListView.builder | Cria a lista de forma dinâmica com base nos dados retirados do Json
BottomNavigatorBar | Leva para a outras telas quando o usuário toca em um dos itens da barra abaixo
Scrollbar | serve para que a tela não tenha problema de tamanho e possa navegar-la
Container | Serve para guardar as informações e o Column em um container
Expanded | Expande o Column, Row or Flex para que os Childs ocupem todo o espaço
Text | Cria um texto na tela
RichText | Cria um texto que inclua formatações na tela
Icon | Mostra um ícone na tela
Padding | Cria um widget que insere nas childs
Wrap | organizar os textos em linhas e colunas
