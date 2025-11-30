## Função

Na tela “Mapa”, o usuário consegue não apenas ter uma visão geral do mapa do jogo, como também tem a possibilidade de clicar no ícone de cada cena para ver uma imagem dela e uma descrição breve sobre ela.

## Programação da tela

a tela de mapa tem a função ReadJson que pega as informações da classe de mapa e coloca as informações em um lista vazia chamada de mapa, que coloca essas informações em uma tela que é um Container que dentro possui um Stack que coloca várias imagens uma sobre a outra e ao clicar em certas imagens vôce é mandando a tela de mapa descrição via um navigator, um MaterialPageRoute e um RouteSettings para levar os dados corretamente.

## Imagem da tela Mapa

<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/2d152f21-f6fc-4810-aec1-ae33d033f949" />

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
Icon | Mostra um ícone na tela
ElevatedButton | Cria um botão
GestureDetector | Detectar toque para ativar uma função
Navigator | Permite a navegação entre páginas
Stack | empilha imagens uma sobre a outra