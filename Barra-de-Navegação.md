## Função 

Permite o usuário navegar pelas telas do nosso aplicativo mobile

## Programação da tela

A tela Main possui uma lista das páginas chamada page que inclui telas do nosso app e um BottomNavigationBar onde caso se aperte algum dos BottomNavigationBarItem mudará os valor da da variável int currentPage, e pelo body da tela main ser a lista page no valor da currentPage

## Imagem da Barra de Navegação

<img width="434" height="87" alt="image" src="https://github.com/user-attachments/assets/701ddd8d-ab68-4901-b0a2-e75885d6983e" />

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