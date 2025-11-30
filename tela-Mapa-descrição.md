## Função 

Mostrar descrição do cenário escolhido

## Programação da tela

A tela de Mapa descrição tem widgets Scrollbar, um Container, um Column e Padding para mostrar os valores pegados, que foram retirados da tela de Mapa e mostra o nome, imagem e descrição do cenario.

## Imagem da Tela Mapa Descriçâo

<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/9979cf2e-579e-4782-9d0f-f68b4424a922" />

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
Image | Mostra uma imagem na tela
Padding | Cria um widget que insere nas childs