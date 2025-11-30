## Função

Na tela “música” o usuário é capaz de ouvir cada uma das músicas autorais desenvolvidas pela Rapportia para o jogo. Ao clicar no nome da música, o usuário pode ouvi-la.

## Programação da tela

A tela de músicas tem função ReadJson que pega as informações da classe de musicas e coloca as informações em um lista vazia chamada de musicas,  Scrollbar, um Container, um Column, um ListView.builder para criar lista aonde se tem Cards com o nome da musica aonde ao clicar no Card leva o usuario a tela de Tocar Musica via um navigator, um MaterialPageRoute e um RouteSettings para levar os dados corretamente.

## Imagem da tela Música

<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/7072c4f7-188a-4633-b73b-c0be0c73037b" />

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
Padding | Cria um widget que insere nas childs
ElevatedButton | Cria um botão
GestureDetector | Detectar toque para ativar uma função
Navigator | Permite a navegação entre páginas