## Função

permite fazer download da figurinha

## Programação da tela

a página de Figurinhas Download tem a função downloadFigura(BuildContext) que serve para pegar a informação da figura.link que pega a imagem do nosso drive, e cria um arquivo de imagem para ser baixado no dispositivo do usuario, essa função é chamada pelo ElevateButton, a cena se constitui de um Container com Collumns e Paddings, Text e Images

## Imagem da tela Download Figurinha

<img width="435" height="1000" alt="image" src="https://github.com/user-attachments/assets/6e0ad9f0-c064-43f1-a3e9-8f95d7542828" />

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