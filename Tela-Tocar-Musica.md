## Função

Tocar a Música escolhida e controlar a duração com o slider

## Programação da tela

a tela de Tocar Musica possui a variavel player, sendo um AudioSource e as funçôes de formatDuration(Duration d), handlePlayPause() e tocarMusica(musica), que respectivamente formata a duração, controla o pause e play e toca a musica, a tela mostra um Image, Slider e IconButton para escutar a musica e controla a vontade do usuario.

## Imagem da tela Tocar Música
<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/0c0c94e7-9834-4aae-9d4f-e044801ddf9a" />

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
Slider | Criar um slider na tela que serve para ser um valor em um alcance de valores
Text | Cria um texto na tela
Image | Mostra uma imagem na tela
Icon | Mostra um ícone na tela
IconButton | Mostra um ícone que é interagil, tal como um botão, na tela
Padding | Cria um widget que insere nas childs
