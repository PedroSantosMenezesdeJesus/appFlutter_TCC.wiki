## Função

Com o objetivo de tornar o aplicativo mais aconchegante e acolhedor, foi disposta uma página em que várias figurinhas referentes ao jogo estão. Ao clicar em cima da imagem, o usuário é encaminhado para uma página em que se encontra um botão de download, para que caso o usuário queira baixar a imagem em seu aparelho eletrônico, isso seja possível.

## Programação da tela

a tela de figurinha tem a função ReadJson que pega as informações da classe de Figuras e coloca as informações em um lista vazia chamada de figuras, que colocar em um GriedView com Containers das imagens das figuras que ao clique leva a página de Figurinhas Download via um navigator, um MaterialPageRoute e um RouteSettings para levar os dados corretamente.

## Imagem da tela Figurinha

<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/b269816b-92f6-492d-a65c-f3cb57511060" />

## Widgets usadas

Widgets | Função
-- | --
MaterialApp | É a base da aplicação Flutter
Scaffold | Estrutura geral da tela
AppBar | A barra no topo com o título do app
Center | Centraliza os elementos na tela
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
SizedBox | guarda o GridView
GridView | coloca imagens em uma grade
