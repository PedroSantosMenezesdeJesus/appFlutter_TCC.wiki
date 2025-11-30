## Função

Na página “personagens”, o usuário poderá rolar por ela e escolher entre todos os personagens do jogo, sobre qual ela gostaria de saber mais. Ao clicar em cima da imagem de quem o usuário gostaria de ver mais informações, ele será encaminhado para uma nova aba, onde se encontra uma breve descrição dele(a).

## Programação da tela

A tela de personagem tem a função ReadJson que pega as informações da classe de Personagens e coloca as informações em um lista vazia chamada de personagens, se usa um Scrollbar, um Container, um Column e um ListView.builder para criar lista aonde se tem o nome e imagem dos personagens aonde ao clicar na imagem leva o usuario a tela de personagens descrição via um navigator, um MaterialPageRoute e um RouteSettings para levar os dados corretamente.

## Imagens da Tela Personagens

<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/bc6fa759-9a2d-4cd0-9749-a835278e31f9" />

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
ElevatedButton | Cria um botão
GestureDetector | Detectar toque para ativar uma função
Navigator | Permite a navegação entre páginas